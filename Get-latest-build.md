This repo has CD enabled for `apic-extension`. After every PR merged, the CD pipeline will be triggered and generate a build for latest code. You can follow below steps to get the latest build:

1. Go to https://github.com/blackchoey/azure-cli-extensions/actions/workflows/CD.yml
2. Open the latest workflow run
3. Download the release artifact in the workflow run 
![image](https://github.com/blackchoey/azure-cli-extensions/assets/16605901/7b27cb7a-0dc1-4d29-ad0f-c93ecc1aa00b)
4. Extract the release artifact, you will get a .whl file for apic-extension. For example, `apic_extension-1.0.0+473617-py3-none-any.whl`.
5. Run `az extension remove --name apic-extension` to remove existing apic-extension
6. Run `az extension add --source <path-to-whl-file>` to install the latest build. For example, `az extension add --source "C:\apic_extension-1.0.0+473617-py3-none-any.whl`.
7. [Optional] You could run `az -v` to verify the apic-extension version you installed.
![image](https://github.com/blackchoey/azure-cli-extensions/assets/16605901/55c8ad93-0209-407c-9d00-567c66ae294f)
