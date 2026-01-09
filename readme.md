Pre-setup) Install LVM storage class for etc
Install 1.6TB drives in worker nodes RU5, RU6 and RU7
Install LVM storage operator
Create new LVMcluster (note, log into the nodes and get the 1.6T disk by path:
apiVersion: lvm.topolvm.io/v1alpha1
kind: LVMCluster
metadata:
  name: hcp-etcd-lvmcluster
  namespace: lvm-storage
spec:
  storage:
    deviceClasses:
    - default: true
      deviceSelector:
        paths:
        - /dev/disk/by-path/pci-0000:62:00.0-nvme-1
      fstype: xfs
      name: hcp-etcd
      nodeSelector:
        nodeSelectorTerms:
        - matchExpressions:
          - key: isf.ibm.com/lvm-node
            operator: In
            values:
            - ""
      thinPoolConfig:
        chunkSizeCalculationPolicy: Static
        metadataSizeCalculationPolicy: Host
        name: thin-pool-1
        overprovisionRatio: 10
        sizePercent: 90

0) Install OpenShift Virtualization
   Customize Hyperconverged CR:
   1. Improve performance by changing vCPU limit ratio from 10:1 to 4:1
      resourceRequirements:
        vmiCPUAllocationRatio: 4
      (default is 10:1 which is too aggresive)

   2. Overcommit memory limit versus requested by 150% on virt-launcher pods
       higherWorkloadDensity:
         memoryOvercommitPercentage: 150
       (you cannot do this however when using GPU passthrough)

   3.  Enabled Kernel Samepage Merging from Settings GUI

1) Allow wild-card routes on Hub cluster:
   oc patch ingresscontroller -n openshift-ingress-operator default \
     --type=json \
     -p '[
       {
         "op": "add",
         "path": "/spec/routeAdmission",
         "value": {
           wildcardPolicy: "WildcardsAllowed"
         }
       }
     ]'

2) Configure MetalLB on base cluster with at least four IP Addresses available
   in pool (FDF S3, STS and Provider API will steal three of them, and one will
   be free in this example for your managed cluster's API VIP)

cat <<EOF | oc apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: metallb-system
  labels:
    openshift.io/cluster-monitoring: "true"
  annotations:
    workload.openshift.io/allowed: management
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: metallb-operator-operatorgroup
  namespace: metallb-system
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: metallb-operator
  namespace: metallb-system
spec:
  channel: "stable"
  name: metallb-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF

Wait for MetalLB to install, then apply ip pool and service

cat <<EOF | oc apply -f -
apiVersion: metallb.io/v1beta1
kind: MetalLB
metadata:
  name: metallb
  namespace: metallb-system
---
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: metallb
  namespace: metallb-system
spec:
  addresses:
  - 129.40.101.217-129.40.101.220
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: l2advertisement
  namespace: metallb-system
spec:
  ipAddressPools:
   - metallb
EOF

3) Install OpenShift Virtualization operator (make sure passthrough VMX
   is enabled on nodes before creating HyperConverged CRD)

4) Increase pod max to 500 on workers:

   cat - >set-max-pods.yaml <<EOF
apiVersion: machineconfiguration.openshift.io/v1
kind: KubeletConfig
metadata:
  name: set-max-pods
spec:
  machineConfigPoolSelector:
    matchLabels:
      pools.operator.machineconfiguration.openshift.io/worker: ""
  kubeletConfig:
    podsPerCore: 0
    maxPods: 500
EOF
   oc apply -f set-max-pods.yaml

5) When creating credentials (pull-secret and public-key) add everything now
   like IBM CP registry as the HCP pull-secret cannot be edited from the
   hosted clusters, only from secret/pull-secret in the clusters-<hcpname>
   on the provider cluster

   oc get secret pull-secret -n openshift-config -o json | \
      jq '.data[".dockerconfigjson"]' | tr -d '"' | \
      base64 -d - | jq -c . >hcp-creds

6) Select RWX/Block for the worker PVCs so the nodepool will be live migratable

7) Deploy Fusion base, FDF and backup agent on HCP cluster
   On the Hub, first update ConfigMap fusion-addon-config in
   ibm-spectrum-fusion-ns

   data:
     clusters: |
       <consumer_cluster_name>: |
         "fusion-install-namespace": "ibm-spectrum-fusion-ns"
         "backup-storage-class-name": "ocs-storagecluster-ceph-rbd"
         "backup-restore-spoke-ns": "ibm-backup-restore"

   oc label managedcluster <consumer_cluster_name> isf.ibm.com/fusion-base=''
   oc label managedcluster <consumer_cluster_name> isf.ibm.com/fusion-fdf-quota=4096Gi
   oc label managedcluster <consumer_cluster_name> isf.ibm.com/fusion-fdf=''
   oc label managedcluster <consumer_cluster_name> isf.ibm.com/fusion-backup=''

7) If only using kubevirt-csi-infra-default storageclass:
   Set ocs-storagecluster-rbdplugin-snapclass on your Hub as default snapshot
   class (otherwise snapshot requests will hang on the spoke):
   Add annotation: snapshot.storage.kubernetes.io/is-default-class: "true" 

   Otherwise, if using Fusion Data Foundation client:
   Add annotation for your spoke's RBD  storageclass:

   oc annotate sc ocs-storagecluster-ceph-rbd \
      storageclass.kubernetes.io/is-default-class="true"

To shutdown the spoke cluster (after you scaled down apps holding PVCs):
1) Scale down the worker nodes
   oc scale nodepool nodepool1 -n clusters --replicas=0

2) Stop the hypershift operator to prevent it from autostarting the HCP
   oc scale deployment -n hypershift --all --replicas=0

3) Scale down the HCP
   oc scale deployment -n clusters-hcp1 --all --replicas=0
   oc scale statefulsets -n clusters-hcp1 --all --replicas=0

To start the spoke cluster back up:
1) Scale up the hyershift operator to autostart the HCP
   oc scale deployment -n hypershift --all --replicas=2

2) Scale up the worker nodes
   oc scale nodepool nodepool1 -n clusters --replicas=2

To add an additional nodepool:
  hcp create nodepool kubevirt \
    --cluster-name hcp1 \
    --name small-worker \
    --node-count 2 \
    --memory 8Gi \
    --cores 4 \
    --node-upgrade-type InPlace \
    --root-volume-size 300 \
    --root-volume-storage-class ocs-storagecluster-ceph-rbd-virtualization \
    --root-volume-volume-mode Block \
    --root-volume-access-modes ReadWriteMany

To change a pull-secret on a spoke:
oc get hostedcluster hcp1 -n clusters -o yaml | grep pullsecret
oc edit secret pullsecret-cluster-hcp1 -n clusters

Note that your CIDR must not conflict with the Hub cluster's CIDR.
Default Hub cluster would be 10.128.0.0/14 and service network
172.30.0.0/16, the default spoke wants 10.132.0.0/14 and 
172.31.0.0/16 which should be fine, otherwise specify it:

Example 1:
For Fusion HCI using default shared ingress and pod network:

hcp create cluster kubevirt \
  --name testhcp1 \
  --node-pool-replicas 5 \
  --node-upgrade-type InPlace \
  --pull-secret hcp-creds \
  --ssh-key id_rsa.pub \
  --memory 80Gi \
  --cores 24 \
  --root-volume-size 300 \
  --release-image quay.io/openshift-release-dev/ocp-release:4.18.23-multi \
  --etcd-storage-class lvms-hcp-etcd \
  --infra-availability-policy HighlyAvailable \
  --root-volume-storage-class ocs-storagecluster-ceph-rbd-virtualization \
  --root-volume-volume-mode Block \
  --root-volume-access-modes ReadWriteMany \
  --cluster-cidr "10.136.0.0/14" \
  --service-cidr "172.32.0.0/16" \
  --render \
  --render-sensitive >create-testhcp1.yaml
oc apply -f create-testhcp1.yaml

Example 2:
Disable default shared ingress router, create standalone cluster.domain

hcp create cluster kubevirt \
  --name testhcp1 \
  --node-pool-replicas 5 \
  --node-upgrade-type InPlace \
  --pull-secret hcp-creds \
  --ssh-key id_rsa.pub \
  --memory 80Gi \
  --cores 24 \
  --root-volume-size 300 \
  --release-image quay.io/openshift-release-dev/ocp-release:4.18.23-multi \
  --etcd-storage-class lvms-hcp-etcd \
  --infra-availability-policy HighlyAvailable \
  --root-volume-storage-class ocs-storagecluster-ceph-rbd-virtualization \
  --root-volume-volume-mode Block \
  --root-volume-access-modes ReadWriteMany \
  --cluster-cidr "10.136.0.0/14" \
  --service-cidr "172.32.0.0/16" \
  --base-domain ibm.com \
  --render \
  --render-sensitive >create-testhcp1.yaml
oc apply -f create-testhcp1.yaml

# Get ingress HTTP and HTTPS NodePort values
echo -n "HTTP: "
oc --kubeconfig testhcp1-kubeconfig get services \
  -n openshift-ingress router-nodeport-default \
  -o jsonpath='{.spec.ports[?(@.name=="http")].nodePort}'
echo
echo -n "HTTPS: "
oc --kubeconfig testhcp1-kubeconfig get services \
  -n openshift-ingress router-nodeport-default \
  -o jsonpath='{.spec.ports[?(@.name=="https")].nodePort}'
echo

# Create Service export of NodePorts on Hub cluster
cat <<EOF | oc apply -f -
apiVersion: v1
kind: Service
metadata:
  labels:
    app: testhcp1
  name: testhcp1-apps
  namespace: clusters-testhcp1
spec:
  ports:
  - name: https-443
    port: 443
    protocol: TCP
    targetPort: <https_node_port> 
  - name: http-80
    port: 80
    protocol: TCP
    targetPort: <http_node_port> 
  selector:
    kubevirt.io: virt-launcher
  type: LoadBalancer
EOF

# Setup DNS for ingress router
oc -n clusters-testhcp1 get service testhcp1-apps \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}'

Example 3:
For Fusion HCI using routable Virtualization VLAN:
Requires DHCP relay and DHCP pool on VLAN 300 in this example.
Custom ingress will run on MetalLB LoadBalancer IP in VLAN 300

Add NNCP and VLAN on trunk link through GUI, create NAD using form
and then edit both the NNCP and NAD to force MTU to 9000:

apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
metadata:
  name: br300-bond0-policy
spec:
  desiredState:
    interfaces:
    - description: VLAN interface
      name: bond0.300
      state: up
      type: vlan
      vlan:
        base-iface: bond0
        id: 300
    - bridge:
        options:
          stp:
            enabled: false
        port:
        - name: bond0.300
      description: Linux Bridge
      mtu: 9000
      name: br300
      state: up
      type: linux-bridge

apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
 name: nad-vlan300
 namespace: clusters-testhcp1
spec:
 config: |-
    {
       "cniVersion": "0.3.1",
       "name": "nad-vlan300",
       "type": "bridge",
       "bridge": "br300",
       "ipam": {},
       "macspoofchk": true,
       "mtu": 9000,
       "preserveDefaultVlan": false
    }

# Disable default pod network, enable custom multus CNI NAD VLAN
# Customize pod CIDR and Service network to be unique from provider cluster
# and any cluster it will share a clusterset with

hcp create cluster kubevirt \
  --name testhcp1 \
  --node-pool-replicas 5 \
  --node-upgrade-type InPlace \
  --pull-secret hcp-creds \
  --ssh-key id_rsa.pub \
  --memory 80Gi \
  --cores 24 \
  --root-volume-size 300 \
  --release-image quay.io/openshift-release-dev/ocp-release:4.18.23-multi \
  --etcd-storage-class lvms-hcp-etcd \
  --infra-availability-policy HighlyAvailable \
  --root-volume-storage-class ocs-storagecluster-ceph-rbd-virtualization \
  --root-volume-volume-mode Block \
  --root-volume-access-modes ReadWriteMany \
  --cluster-cidr "10.136.0.0/14" \
  --service-cidr "172.32.0.0/16" \
  --attach-default-network=false \
  --additional-network name:clusters-testhcp1/nad-vlan300 \
  --base-domain pbm.ihost.com \
  --render \
  --render-sensitive >testhcp1.yaml

oc apply -f testhcp1.yaml
oc apply -f nad-vlan300.yaml

Once your workers are online, install MetalLB, assign one IP for ingress:

cat <<EOF | oc apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: metallb-system
  labels:
    openshift.io/cluster-monitoring: "true"
  annotations:
    workload.openshift.io/allowed: management
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: metallb-operator-operatorgroup
  namespace: metallb-system
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: metallb-operator
  namespace: metallb-system
spec:
  channel: "stable"
  name: metallb-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF

Wait for MetalLB to install, then apply ip pool and service

cat <<EOF | oc apply -f -
apiVersion: metallb.io/v1beta1
kind: MetalLB
metadata:
  name: metallb
  namespace: metallb-system
---
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: metallb
  namespace: metallb-system
spec:
  addresses:
  - 129.40.103.195-129.40.103.195
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: l2advertisement
  namespace: metallb-system
spec:
  ipAddressPools:
   - metallb
---
kind: Service
apiVersion: v1
metadata:
  annotations:
    metallb.universe.tf/address-pool: metallb
  name: metallb-ingress
  namespace: openshift-ingress
spec:
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 80
    - name: https
      protocol: TCP
      port: 443
      targetPort: 443
  selector:
    ingresscontroller.operator.openshift.io/deployment-ingresscontroller: default
  type: LoadBalancer
EOF

Example 4:
Small virtual hub cluster:

hcp create cluster kubevirt \
  --name hcp1 \
  --node-pool-replicas 2 \
  --node-upgrade-type InPlace \
  --pull-secret hcp-creds \
  --ssh-key /home/kens/.ssh/id_rsa.pub \
  --memory 32Gi \
  --cores 32 \
  --root-volume-size 300 \
  --release-image quay.io/openshift-release-dev/ocp-release:4.19.18-multi \
  --etcd-storage-class lvms-hcp-etcd \
  --infra-availability-policy HighlyAvailable \
  --root-volume-storage-class ocs-storagecluster-ceph-rbd-virtualization \
  --root-volume-volume-mode Block \
  --root-volume-access-modes ReadWriteMany \
  --cluster-cidr "10.132.0.0/14" \
  --service-cidr "172.31.0.0/16" \
  --render \
  --render-sensitive >create-hcp1.yaml
oc apply -f create-hcp1.yaml

hcp create cluster kubevirt \
  --name hcp2 \
  --node-pool-replicas 2 \
  --node-upgrade-type InPlace \
  --pull-secret hcp-creds \
  --ssh-key /home/kens/.ssh/id_rsa.pub \
  --memory 32Gi \
  --cores 32 \
  --root-volume-size 300 \
  --release-image quay.io/openshift-release-dev/ocp-release:4.19.18-multi \
  --etcd-storage-class lvms-hcp-etcd \
  --infra-availability-policy HighlyAvailable \
  --root-volume-storage-class ocs-storagecluster-ceph-rbd-virtualization \
  --root-volume-volume-mode Block \
  --root-volume-access-modes ReadWriteMany \
  --cluster-cidr "10.136.0.0/14" \
  --service-cidr "172.32.0.0/16" \
  --render \
  --render-sensitive >create-hcp2.yaml
oc apply -f create-hcp2.yaml

Custom worker labels:
for the platform-xl nodepool:
  spec:
    nodeLabels:
      dominodatalab.com/node-pool: "platform"
 
for the small/med/large nodepools:
  spec:
    nodeLabels:
      dominodatalab.com/node-pool: "default"

Configure OAuth for htpasswd:
#
# On Hub cluster
#
cat <<EOF | oc apply -f -
apiVersion: v1
data:
  htpasswd: a2VuczokMnkkMDUkbzkuY2JzVkRPRnJDSHBRUS4ycE5BZVdTRmdORHF2bER6ZGZkS1VsbS9NYWhTdndwQTZoUG0KbWF0dHc6JDJ5JDA1JDM5Ymk4cDlIb3hManpTWGNnNDV4Mi42dmRkSGdob1kwNUQwWEpudTQvWmYuRGwxS0xrMzND
kind: Secret
metadata:
  name: hcp1-htpasswd-h52kz
  namespace: clusters
type: Opaque
EOF

oc patch hostedcluster hcp1 -n clusters \
      --type=merge \
      -p '{
        "spec": {
          "configuration": {
            "oauth": {
              "identityProviders": [
                {
                  "htpasswd": {
                    "fileData": {
                      "name": "hcp1-htpasswd-h52kz"
                    }
                  },
                  "mappingMethod": "claim",
                  "name": "htpasswd",
                  "type": "HTPasswd"
                }
              ]
            }
          }
        }
      }'

#
# On managed cluster
#
cat <<EOF | oc apply -f -
apiVersion: user.openshift.io/v1
kind: Group
metadata:
  name: cluster-admins
users:
- kens
- mattw
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-admins-group-rb
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- apiGroup: rbac.authorization.k8s.io
  kind: Group
  name: cluster-admins
EOF
