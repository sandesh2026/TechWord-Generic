# 🚀 Top 30 Most Used Kubernetes Commands

These are the most commonly used Kubernetes (`kubectl`) commands for daily DevOps work and interviews.

---

## 📌 1–10: Daily Monitoring Commands

1. `kubectl get pods` – List all pods  
2. `kubectl get deployments` – List deployments  
3. `kubectl get services` – List services  
4. `kubectl get nodes` – Show cluster nodes  
5. `kubectl describe pod {pod-name}` – Detailed pod information  
6. `kubectl logs {pod-name}` – View container logs  
7. `kubectl top pods` – Check pod CPU and memory usage  
8. `kubectl top nodes` – Check node resource usage  
9. `kubectl cluster-info` – Display cluster information  
10. `kubectl api-resources` – List available API resources  

---

## 📌 11–20: Deployment & Configuration

11. `kubectl apply -f file.yaml` – Create or update resources  
12. `kubectl create -f file.yaml` – Create resources  
13. `kubectl delete -f file.yaml` – Delete resources  
14. `kubectl delete pod {pod-name}` – Delete a specific pod  
15. `kubectl edit deployment {name}` – Edit a live deployment  
16. `kubectl scale deployment {name} --replicas=3` – Scale application  
17. `kubectl expose deployment {name}` – Create a service  
18. `kubectl rollout status deployment {name}` – Check rollout status  
19. `kubectl rollout undo deployment {name}` – Rollback deployment  
20. `kubectl patch deployment {name}` – Update part of a deployment  

---

## 📌 21–30: Debugging & Advanced Commands

21. `kubectl exec -it {pod-name} -- bash` – Access container shell  
22. `kubectl port-forward pod/{pod-name} 8080:80` – Forward local port  
23. `kubectl cp {pod}:/path ./local` – Copy files from pod  
24. `kubectl config get-contexts` – List cluster contexts  
25. `kubectl config use-context {context}` – Switch context  
26. `kubectl get events` – View cluster events  
27. `kubectl get all` – List all resources in namespace  
28. `kubectl drain {node}` – Safely remove node for maintenance  
29. `kubectl cordon {node}` – Mark node unschedulable  
30. `kubectl uncordon {node}` – Enable scheduling on node  
