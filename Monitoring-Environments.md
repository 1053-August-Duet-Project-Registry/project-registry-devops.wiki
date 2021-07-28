Monitoring for the dev and staging clusters are handled through istio and Grafana. To view logs and see resource usage, follow these steps:

1. Download istio, following the instructions [here](https://istio.io/latest/docs/reference/commands/istioctl/#istioctl-dashboard-grafana)
2. Run `istioctl dashboard grafana --kubeconfig /path/to/KUBECONFIG`. If a browser tab is not immediately opened, navigate to `localhost:3000`.
3. Once Grafana is up, go to 'Dashboards' on the left side menu, then 'Manage'
4. Click on the 'Project Regsitry' folder, then 'Resource Monitoring Dashboard'