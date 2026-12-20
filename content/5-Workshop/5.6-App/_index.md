---
title: "Stage 05: Deploying to EKS"
date: 2026-12-20T00:00:00+07:00
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### Check the manifests

Each Deployment asks for one replica and uses the `1.3.0` image on Amazon ECR Public, so you do not have to build the application on your machine.

Open `03_ingress/01_ingress_http_ip_mode.yaml`. Our test run opened HTTP to `0.0.0.0/0`. When you rebuild it, limit the CIDR to the people in your lab. Stop here if the context is not the right cluster.

```bash
cd "$APP" || exit 1
m=02_RetailStore_Microservices
kubectl config current-context
kubectl -n default apply --dry-run=server -R \
  -f 01_secretproviderclass/ -f "$m/" -f 03_ingress/
```

The dry run sends the request to the API server for checking and creates nothing. If it reports a missing SecretProviderClass CRD, go back to the c16 file of stage 03. If a ConfigMap still has an endpoint from an earlier deployment, fix it before going on.

### Deploy in dependency order

```bash
kubectl -n default apply -f 01_secretproviderclass/
kubectl -n default apply -f "$m/01_catalog/05_catalog_mysql_externalname_service.yaml"
kubectl -n default apply -f "$m/01_catalog/" -f "$m/02_cart/" -f "$m/04_orders/" -f "$m/03_checkout/"
kubectl -n default rollout status deploy/catalog deploy/carts deploy/orders deploy/checkout --timeout=240s
kubectl -n default apply -f "$m/05_ui/"
kubectl -n default rollout status deploy/ui --timeout=180s
kubectl -n default get pods,svc
kubectl -n default get secret catalog-db orders-db -o name
```

Read the output after each command. If a Deployment is not ready, look at its Events first. FailedMount usually comes from the association, the ServiceAccount, the permission to read the secret or the volume. If you change a ConfigMap that is loaded as environment variables, the Pod has to be recreated to pick up the new values, and the cluster needs room for it.

### Open the store through the ALB

This step creates an ALB and starts to cost money.

```bash
kubectl -n default apply -f 03_ingress/
kubectl -n default get ingress retail-store-http-ip-mode
kubectl -n default describe ingress retail-store-http-ip-mode
```

Wait until the ADDRESS column shows a real hostname (ignore sample hostnames that contain xxxx). In EC2, find the ALB under Load Balancers and open its Target Groups. The target type should be IP, the port 8080 and the status Healthy. The health check path is `/actuator/health/readiness`. If the ALB never appears, read the Events and the controller log, and check the tags on the public subnets.

Documentation: [kubectl apply](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_apply/), [ALB on EKS](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html).
