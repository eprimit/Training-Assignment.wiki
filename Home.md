Welcome to the Training-Assignment wiki!

ReplicaSet
1. What are the differences file-wise?
Ans : kubia-rc.yaml is a Relication controller file which uses specific container port 8080
      Kubia-replicaset.yaml us a replica set file which has match labels options  and api version seems not correct.

2. Run the kubia-replicaset.yaml
Ans : Gives error for apiVersion "apps/v1beta2"

3. Identify what commands can be run after "kubectl apply...."
Ans : kubectl apply -f kubia-replicaset.yaml

4. Make a service over these pods (kubia-replicaset) and see if the service picks up the web-service within the pod ("You have hit....." message)
Ans : yes message is coming

5. Negative Testing : change the labels of the pod and see if the service is still applied on those pods
Ans : No it is not applied