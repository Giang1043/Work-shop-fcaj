---
title: "Verifying an order"
date: 2026-12-20T00:00:00+07:00
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### Check the system status

```bash
cd "$APP" || exit 1
kubectl config current-context
./verify.sh
kubectl -n default get ingress retail-store-http-ip-mode \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}{"\n"}'
```

In the check on 20 December 2026, all five Deployments were at 1/1, the UI reached all 4 backends, Catalog listed 12 products and the home page returned HTTP 200. The script only reads the status and the type of data store. It does not place an order.

### Place a test order

1. Run the SQS count command below the list and write the number down. Then open the store over HTTP with the current hostname.
2. Choose the Aqua Ace GT if it is still in the catalog and add one to the cart. In DynamoDB, open Explore items and query the test customer ID with the `idx_global_customerId` index to see that cart.
3. Go to Checkout and enter fake delivery and payment data. The cart should stay the same through these steps.
4. Confirm the order once and write down the order ID. Look it up through Orders, open the cart again and repeat the SQS count.

```bash
QUEUE_URL=$(terraform -chdir="$DATA" output -raw orders_sqs_queue_url)
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" --region us-east-1 \
  --attribute-names ApproximateNumberOfMessages
```

### Our results

We opened the UI with `kubectl port-forward`. After adding the product, DynamoDB and the Checkout session in Redis both recorded one item. After the order was placed, Orders returned exactly one order matching the confirmation ID and the cart quantity went back to 0.

The [approximate number of available SQS messages](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_GetQueueAttributes.html) went from 0 to 1. We have not opened the message itself, so all this number shows is that one message was sent.

### Look up the order through the Orders API

Enter the full ID from the confirmation screen. The command needs the `services/proxy` permission and downloads the whole order list before `jq` filters it, so use it only in a private lab with fake data.

```bash
set -o pipefail
kubectl config current-context
read -r -p 'Order ID: ' ORDER_ID
kubectl -n default get --raw \
  '/api/v1/namespaces/default/services/http:orders:http/proxy/orders' |
  jq --arg id "$ORDER_ID" '
    if ($id | length) == 0 then error("Missing order ID")
    else [.[] | select(.id == $id)] | length end'
```

The right answer is `1`. If the order is not found, check the ID and the cluster you are connected to before placing another one.

### Check the room for Pods

Open K9s on all namespaces. During our run, 30 system Pods and 5 application Pods used all 35 slots in the cluster. The `04_Verification_Pods` folder has five more manifests, which we only dry-ran and did not create. For that reason, do not `apply` the whole stage 05 folder at once.
