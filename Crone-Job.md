1. go to cronjob.yaml (/root/kubernetes-training/04-controllers)
Ans : ok gone to path

2. Open the file and change the 1st line to (apiVersion: batch/v1beta1).
Ans : the file version is already v1beta1

3. Run this file
Ans : kubectl apply -f cronejob.yaml

4. Find out what is the command to "get" the running jobs.
Ans : kubectl get cronejobs

5. Observe and if possible, paste the results from your practicals.
Ans : Image can be seen from below path
![image](https://user-images.githubusercontent.com/105621311/168637849-891359d9-3f30-4ca9-a194-f264aec42837.png)

6.Also identify how you would "permanently arrest" the jobs from running.
Ans :  kubectl delete cronjob batch-job-every-fifteen-minutes

6. What is the change from normal Jobs (jobs v/s cronJobs) - Your observation in one sentence
Ans : Cronejobs can be scheduled to run in specific time intervals like 5 min , 15 min etc.