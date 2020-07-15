Welcome to the free5gc-compose wiki!

Impossible project, this is why:
1. Requires direct network access between containers/process. It's not possible on k8s due to, k8s is using service layer, indirect proxy to actual containers/ports
2. Requires bind to specific IP that being set, it's possible on docker but not on k8s again