- If using FN in OCI, there is not pretty way to visualize multiple lines log. But piece by piece in OCI Log
![image](https://user-images.githubusercontent.com/7227589/162995703-77b89fc2-e295-4394-bb53-a2e2774babc9.png)
  - https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functionsexportingfunctionlogfiles.htm
- Since it depends a lot on docker driver, use `podman-docker` alias rpm plugin to workaround in non-docker environment
  - [tracking issue](https://github.com/fnproject/fn/issues/1561)
