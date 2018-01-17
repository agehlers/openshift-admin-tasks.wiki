1.) Create the build config json file
```
oc new-build https://github.com/BCDevOps/openshift-tools.git --context-dir="provisioning/jenkins-slaves/zap/centos"  --name=jenkins-slave-zap -o json  >jenkins-slave-zap.json
```
2.) create the build in openshift
```
  oc project openshift
  oc create -f jenkins-slave-zap.json
```