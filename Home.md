Welcome to the courtiq-backend wiki!

## Adding CI to a new service
1. Create a new respository in [GAR](https://console.cloud.google.com/artifacts/browse/courtiq-backend?hl=en&inv=1&invt=AbjvEA&project=courtiq-backend).
1. Copy service.yaml from an existing service (e.g. user-service) into the current service dir.
2. Edit service.yaml and change the following key values:
     * metadata -> name
     * spec -> containers -> name
     * spec -> containers -> image
3. On the service.yaml off all the services, add env var pointing on the new service (key: spec -> containers -> env).
4. On each GHA CI file, clone the configuration of a previous service and change the configuration to the new service.

   Files:
   * .github/workflows/build_and_release.yml
   * .github/workflows/build_image_on_pr.yml
   * .github/workflows/test_on_push.yml

 The next image tag will create image for the new service, push it into the registry and deploy in Cloud Run.