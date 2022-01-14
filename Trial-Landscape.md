## Overview

The **shared** XSK Trial instance is available at: https://trial.apps.xsk.io

## Provision Landscape

To create new landscape (dedicated instance) go through the following steps:

1. Create new **SAP HANA Database User**, as described [here](https://www.xsk.io/setup/sap-hana-database-user/).
1. Obtain access to the XSK Trial Kubernetes cluster _(kubeconfig)_.
1. Create separate Kubernetes **namespace** for the new _landscape_:
    ```
    kubectl create namespace <namespace-name>
    ```
1. Create **hana-cloud-database** secret as described in the [`Create HANA Cloud secret`](https://www.xsk.io/setup/kyma/#steps) step.
    > _**Note:**_ Add `-n <namespace-name>` to the original command, so that the secret would be created in the dedicated namespace:

    ```
     kubectl -n <namespace-name> create secret generic hana-cloud-database \
     --from-literal=DIRIGIBLE_DATABASE_PROVIDER=custom \
     ...
     ```
1. Deploy XSK in the target namespace/landscape as described in the [`Deploy XSK`](https://www.xsk.io/setup/kyma/#steps) step.
    > _**Note:**_ Use the **Deployment (Only)** option and replace all occurrences of the _default_ **namespace** with the `<namespace-name>` as shown:
    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: xsk
      namespace: <namespace-name>
    ...
    apiVersion: v1
    kind: Service
    metadata:
      labels:
        app: xsk
      name: xsk
      namespace: <namespace-name>
    ...
    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata:
      name: xsk-claim
      namespace: <namespace-name>
    ```

    > _**Note:**_ Replace the **DIRIGIBLE_HOST** environment variable as follows:
    ```yaml
    ...
    - name: DIRIGIBLE_HOST
      value: https://<landscape-domain>.apps.xsk.io
    ...
    ```

1. Create **XSUAA Service Instance** as described in the [`Create an XSUAA service instance`](https://www.xsk.io/setup/kyma/#steps) step:
    > _**Note:**_ Update the **redirect-uris** section with the following pattern to match the **xsk.io** domain:
    ```json
    "redirect-uris":[
        "https://<landscape-domain>.apps.xsk.io"
    ]
    ```
1. Create **xsuaa-credentials** secret with the following command:

    ```
    kubectl -n <namespace-name> create secret generic xsuaa-credentials \
    --from-literal=url='<xsuaa-url>' \
    --from-literal=clientid='<xsuaa-clientid>' \
    --from-literal=clientsecret='<xsuaa-clientsecret>' \
    --from-literal=verificationkey='<xsuaa-verificationkey>' \
    --from-literal=xsappname='<xsuaa-xsappname>'
    ```
1. Bind the **xsuaa-credentials** to the XSK deployment by executing the following command:

   ```
   kubectl -n <namespace-name> set env --from=secret/xsuaa-credentials deployment/xsk
   ```