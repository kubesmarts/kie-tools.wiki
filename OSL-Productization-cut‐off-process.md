This guide explains the required steps to cut-off a productization branch for the next OpenShift Serverless Logic release and to prepare the Cekit descriptor files required to build the images.

# Tools

The following tools needs to be installed in your local system:

- Maven `3.9.6`
- Java `17`
- Node `22`
- pnpm `9.3.0`
- Go `1.23.8`

# Repositories info

1. kiegroup/drools
    * Drools project is Java only build and is built on PNC.

2. kiegroup/kogito-runtimes
    * Kogito-runtimes project is Java only build and is built on PNC.

3. kiegroup/kogito-app
    * Kogito-apps project is Java only build and is built on PNC.

4. kiegroup/kogito-examples
    * Kogito-examples project is Java only build and is built on PNC.

5. kubesmarts/osl-images
    * Contains the Operator and Kn Workflow CLI images. Images build are done on OSBS.
        * *Notes*: Before OSL 1.36 the Operator and Kn Workflow CLI images were built from kiegroup/kogito-serverless-operator repository.
    * Contains the offline maven repository for devmode and builder images. Builds are done on PNC.
        * *Notes*: Before OSL 1.36 the offline maven repositories were built from kiegroup/kogito-images repository.

6. kubesmarts/kie-tools
    1. Build all other images and Bundle image.
        * *Notes*: This is the new midstream fork of kie-tools and currently used to build artifacts and images too. Before OSl 1.36 the Bundle image was built from kiegroup/kogito-serverless-operator repository.


# Productization cut-off

When it is decided to have a cut-off for a new OSL version, we first need to make sure that the `main` branches from midstream are in sync with `main` branches from Apache and then we can proceed with the cut-off.

## Cut-off for Java projects

For OSL 1.35 the branch name was `9.102.x-prod` and the version `9.102.0` which becomes `9.102.0.redhat-xxxxx` during productization builds.

This is the version PNC build produces, it will always have this format and in case of rebuilds the XXXXX, usually 00001,  will keep incrementing every time the build is repeated. As a result the productization process is intertwined with cut-off procedures and parts of the product require these repositories built in PNC with the PNC version available. This needs to be kept in mind and updated on kubesmarts/kie-tools & kubesmarts/osl-images repositories product branches in case there is any rebuild of Java projects.

<b style="font-weight:normal;" id="docs-internal-guid-b3390c35-7fff-587e-24fc-01c5c92f7a68"><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:12pt;padding:-9pt 0pt 0pt 0pt;"></p><div dir="ltr" style="margin-left:0pt;" align="left">
PRODUCT_VERSION | PRODUCT_BRANCH | KOGITO_VERSION
-- | -- | --
1.35.0 | 9.102.x-prod | 9.102.0
1.36.0 | 9.103.x-prod | 9.103.0
1.37.0 | 9.104.x-prod | 9.104.0

</div></b>

For projects `kiegroup/drools`, `kiegroup/kogito-runtimes`, `kiegroup/kogito-app` and `kiegroup/kogito-examples` follow the steps:

### Step 1: Create a New Product Branch

Create a new branch from the main branch for the release version.
Example:

```
git checkout main
git pull origin main
git checkout -b 9.104.x-prod
```

### Step 2: Update Version from 999-SNAPSHOT to Release Version

Change all instances of 999-SNAPSHOT to the new release version (e.g., 9.104.0).

Example:

```
find . -name pom.xml | xargs sed -i "s/>999-SNAPSHOT</>9.104.0</g"
```

Verify that all instances were updated:

```
grep -Rni "999-SNAPSHOT" .
```

Note:
We use the find command because Maven’s built-in version update utilities do not cover all the required locations.

Commit the version changes:

```
git status
git add .
git commit -m "Change version from 999-SNAPSHOT to 9.104.0"
```
See [push for Drools 9.102.x-prod branch](https://github.com/kiegroup/drools/commit/099886f1d1e9afa2070a40d537b05c2428d0ebc6).

### Step 3: Remove Non-Product Modules

Remove modules not included in the productized build:

```
./productized/remove_modules.sh ./productized/modules
```

Commit the removal changes:

```
git status
git add .
git commit -m "Remove modules not part of the product"
```

Notes: 
To adjust CI checks for prod branches, you can see previous PRs for those repositories. 
See [Drools PR for 9.102.x-prod branch](https://github.com/kiegroup/drools/pull/85)
You can find those PRs for the other repos looking in PR merged on GitHub.
These updates are done manually for the product branch. On the contrary, nightly builds execute these scripts automatically before executing the build. 

### Step 4: Verify Changes Locally

Before creating the PR, ensure the project builds successfully locally:

Example for Drools

```
mvn install -B -Dmaven.test.failure.ignore=true -Drevapi.skip=true -Denforcer.skip=true -Dgwt.compiler.localWorkers=1 -Dproductized=true -DskipTests=true -Dfindbugs.skip=true -Dspotbugs.skip=true -Dcheckstyle.skip=true -Dmaven.javadoc.skip=true -Dmaven.artifact.threads=25 -DnodeDownloadRoot=http://download.devel.redhat.com/rcm-guest/staging/rhba/dist/node/ -DnpmDownloadRoot=http://download.devel.redhat.com/rcm-guest/staging/rhba/dist/npm/ -DyarnDownloadRoot=http://download.devel.redhat.com/rcm-guest/staging/rhba/dist/yarn/ dependency:tree
```

### Step 5: Push and Create Pull Request

Push your new branch and create a PR for review:

```
git push origin 9.104.x-prod
```

Once reviewed and merged, the repository will be ready for the product build.

### Quick Command Reference

```
git checkout -b 9.104.x-prod
find . -name pom.xml | xargs sed -i "s/>999-SNAPSHOT</>9.104.0</g"
grep -Rni "999-SNAPSHOT" .
git add . && git commit -m "Change version from 999-SNAPSHOT to 9.104.0"
./productized/remove_modules.sh ./productized/modules
git add . && git commit -m "Remove modules not part of the product"
git push origin 9.104.x-prod
```

## Cut-off for kubesmarts/kie-tools repository

1. Create a new branch from `main`, e.g: `9.102.x-prod`
    * No other changes are required, as CI is currently not working properly for this repository and the versions from the poms will be replaced to correct versions during productization build due to PME tool usage.

## Cut-off for Images (kubesmarts/osl-images repository)

1. Create a new branch from `main`, e.g: `9.102.x-prod`

2. Change all versions references from previous release to current and open a PR with those changes.
    * Version change can be done using bash command like: `$ find . -name "*.yaml" | xargs sed -i "s/1.35/1.36/g"`, to change from 1.35 to 1.36 release.

3. After all changes are merged in kubesmarts/osl-images, including the version change, it is needed to update the cachito reference to the sha of commit on the top of the branch.
    * Edit file `osl-operator-image/logic-rhel8-operator-image.yaml` and change `ref` field inside `osbs` block. Push the changes to the prod branch.

There is no example PR yet for this repository as it was created after 1.35 and will be used first time for 1.36 release.

## Cut-off for Images (kubesmarts/kie-tools repository)

1. Create a new branch from `main`, e.g: `9.104.x-prod`

2. Update the release version `package.json` file to the target version. E.g. `1.37.0`. Usually, this version is set to `0.0.0`.

3. Update versions in index.js files.
    * `OSL__branchName` in `packages/redhat-env/env/index.js` with the proper branch name, e.g `1.36`
    * `KIE_TOOLS_BUILD__streamName` in `packages/root-env/env/index.js` with proper stream version, e.g `1.36.0`
    * Variables in `packages/sonataflow-operator/env/index.js`:
       * `SONATAFLOW_OPERATOR__kogitoDataIndexPostgresqlImage=registry.redhat.io/openshift-serverless-1/logic-data-index-postgresql-rhel8:1.37.0`
       * `SONATAFLOW_OPERATOR__kogitoDataIndexEphemeralImage=registry.redhat.io/openshift-serverless-1/logic-data-index-ephemeral-rhel8:1.37.0`
       * `SONATAFLOW_OPERATOR__kogitoJobsServicePostgresqlImage=registry.redhat.io/openshift-serverless-1/logic-jobs-service-postgresql-rhel8:1.37.0`
       * `SONATAFLOW_OPERATOR__kogitoJobsServiceEphemeralImage=registry.redhat.io/openshift-serverless-1/logic-jobs-service-ephemeral-rhel8:1.37.0`
       * `SONATAFLOW_OPERATOR__sonataflowDevModeImage=registry.redhat.io/openshift-serverless-1/logic-swf-devmode-rhel8:1.37.0`
       * `SONATAFLOW_OPERATOR__sonataflowBuilderImage=registry.redhat.io/openshift-serverless-1/logic-swf-builder-rhel8:1.37.0`
       * `SONATAFLOW_OPERATOR__kogitoDBMigratorToolImage=registry.redhat.io/openshift-serverless-1/logic-db-migrator-tool-rhel8:1.37.0`

4. ~~Bootstrap the root of kie-tools~~
    * ~~From kie-tools root directory run `$ pnpm bootstrap`~~  [*Note*] you can skip this as we need only images to be bootstraped which is next step 
    * Set environment variable to enable container image builds: `export KIE_TOOLS_BUILD__buildContainerImages=true`

5. Bootstrap each image that needs to be productized
    * `pnpm -F 'osl-data-index-ephemeral-image...' -F 'osl-data-index-postgresql-image...' -F 'osl-jobs-service-ephemeral-image...' -F 'osl-jobs-service-postgresql-image...' -F 'osl-swf-builder-image...' -F 'osl-swf-devmode-image...' -F 'osl-management-console-image...' -F 'osl-db-migrator-tool-image...' -F 'osl-operator-bundle-image...' -F '!@kie-tools/dmn-marshaller-backend-compatibility-tester' --workspace-concurrency=1 build:prod`

6. ~~Build the dependencies of `osl-management-console-image` to avoid issues with Kogito/Drools versions later~~
    * ~~`pnpm -r -F '@osl/osl-management-console-image...' build:dev`~~
   
    NOTE : The explicit separate dependency build step for osl-management-console-image is no longer in the script, these dependencies are handled within the unified build flow now.

7. ~~Export productized versions as env variables~~
    * ~~`export KOGITO_RUNTIME_version=9.103.0.redhat-00002`~~
    * ~~`export SONATAFLOW_QUARKUS_DEVUI_VERSION=${KOGITO_RUNTIME_version}`~~
    * ~~`export QUARKUS_PLATFORM_GROUPID=com.redhat.quarkus.platform`~~
    * ~~`export QUARKUS_PLATFORM_version=3.15.4.redhat-00001`~~

  NOTE : Exporting product version environment variables is no longer a core focus of the automated workflow. By default, these variables are managed within the build system, and manual overrides should only be applied when necessary.

8. ~~Run build:dev for each prod image~~
    * ~~`pnpm -F '@osl/osl-data-index-ephemeral-image' -F '@osl/osl-data-index-postgresql-image' -F '@osl/osl-jobs-service-ephemeral-image' -F '@osl/osl-jobs-service-postgresql-image' -F '@osl/osl-swf-builder-image' -F '@osl/osl-swf-devmode-image' -F '@osl/osl-management-console-image' -F '@osl/osl-db-migrator-tool-image' build:dev`~~

   NOTE : The previous approach of executing build:dev individually for each production image has been deprecated. The current process consolidates the build into a single, targeted build:prod command leveraging filter flags.

9. Commit all changes done in the images and open a PR to properly prod branch. To stage all required files, you can use:
    * `git add .`
    * `git commit -m "update OSL images to version 1.36 CR1"`
    * *Notes*: As a reference, you can take a look at the PR that was opened for OSL 1.35 CR1: https://github.com/kubesmarts/kie-tools/pull/23

## Build bundle Operator Image (kubesmarts/kie-tools repository)

The last image that is missing to be prepared is the Bundle image. The bundle image depends on the sha256 of the productized Operator that at this point may have been built or not yet. Anyway, the steps to prepare the bundle are the following ones.

1. Bootstrap the bundle image
    * `pnpm bootstrap -r -F '@osl/osl-operator-bundle-image...'`

2. Export required variables
    * `export USE_IMAGE_DIGESTS=true`
    * `export OSL_OPERATOR_IMAGE__buildTag=sha256:<operator_sha>`
    * *Notes*: To find the operator sha you can either manually look on Brew for the latest build or run a helper script which is available on kie-tools repository: `./packages/osl-operator-bundle-image/resources/scripts/get-images-sha.sh 1.35`

3. Run build:dev for bundle image
    * `pnpm -F '@osl/osl-operator-bundle-image'... build:dev`

4. Commit all changes done in the bundle image and open a PR to properly prod branch. To stage all required files, you can use:
    * `git add packages/osl-operator-bundle-image/`
    * `git add -f packages/osl-operator-bundle-image/generated/bundle/manifests/logic-operator-rhel8.clusterserviceversion.yaml`
    * `git commit -m "update bundle image to version 1.35 CR1"`