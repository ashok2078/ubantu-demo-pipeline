                                             Ubuntu Demo Pipeline

Jenkins Declarative Pipeline example on Ubuntu covering repository checkout, workspace inspection, and Docker image build.

## Pipeline Stages
- Checkout: Pulls code from the GitHub repository via SCM.
- Build & Inspect: Prints the current working directory and workspace contents.
- Docker Build: Builds a versioned Docker image (`demo-pipeline-app:${BUILD_NUMBER}`).

## How to Run in Jenkins
1. Create a Pipeline job in Jenkins.
2. Under **Pipeline > Definition**, select **Pipeline script from SCM** and choose **Git**.
3. Enter `https://github.com/ashok2078/ubantu-demo-pipeline.git`, set branch specifier to `*/main`, and keep **Script Path** as `Jenkinsfile`.
4. Click **Save** and **Build Now**.
