# Jenkins-CI-CD
CI/CD stages and pipeline files.

**Stages in CI/CD:**
CI/CD is a methodology that uses a series of automated stages to streamline the software development lifecycle, from code commit to deployment. CI/CD stands for **Continuous Integration** and **Continuous Delivery** or **Continuous Deployment**.

Here are the key stages of a typical CI/CD pipeline:

### 1. Source (Continuous Integration Starts Here)
This is the starting point of the pipeline. The moment a developer commits new code to a version control system like Git, it triggers the CI/CD pipeline. This stage ensures that all code changes are tracked and managed in a central repository, which is a prerequisite for automation.

### 2. Build
In the build stage, the pipeline takes the source code from the repository and compiles it into a runnable "artifact." This could be a JAR file for a Java application, a Docker image for a containerized app, or a bundle of web assets. This stage also includes dependency resolution, ensuring all necessary libraries and components are included. 

***

### 3. Test
After a successful build, the pipeline runs a series of **automated tests** to validate the new code and ensure it hasn't broken any existing functionality. There are various types of tests that can be run here:
* **Unit Tests:** These are fast tests that check individual units of code in isolation.
* **Integration Tests:** These verify that different components of the application work together correctly.
* **Static Code Analysis:** Tools scan the code for common vulnerabilities, code smells, and adherence to coding standards.

***

### 4. Deploy (Continuous Delivery Starts Here)
This is the "CD" part of the pipeline. Once the code passes all the automated tests, it's ready to be deployed. The deploy stage takes the artifact created in the build stage and deploys it to a target environment. This is where the distinction between Continuous Delivery and Continuous Deployment becomes important.

* **Continuous Delivery:** The pipeline **automatically** deploys the artifact to a staging or testing environment, where it's ready for a manual deployment to production. A human decision is still required to push the changes live.
* **Continuous Deployment:** This is a step further. The pipeline **automatically** deploys the artifact all the way to the production environment, making the new code immediately available to users, assuming all tests passed. This requires a high degree of confidence in the automated testing suite. 

***
### 5. Monitoring and Feedback
After deployment, the process doesn't stop. Monitoring tools track the application's performance and behavior in the live environment. If any issues or errors are detected, the system provides feedback to the development team, which can then trigger a new CI/CD cycle to fix the problem. This creates a **continuous feedback loop** that helps teams quickly respond to issues and improve the software. 

===================================================================================================

What is the Master-Slave Architecture in Jenkins?

The master-slave architecture is a distributed system setup in Jenkins where a master node delegates work to one or more slave nodes. The master node is the central controller, while the slave nodes are worker machines that perform the actual tasks. This design allows Jenkins to handle large and complex build processes by distributing the load across multiple machines.

Components of the Architecture
Master Node:

Responsible for scheduling jobs.

Maintains the build configurations, plugins, and user interfaces.

Delegates tasks to slave nodes when necessary.

Slave Node:

A worker machine that performs tasks assigned by the master.

Runs build jobs in its environment (e.g., Linux, Windows, macOS).

Communicates with the master to send job statuses and logs.

How Does It Work?
When a build is triggered on the Jenkins master, it evaluates where the job can best be executed based on resource availability, node labels, or specific job configurations. If the job requires a specific environment, it will delegate the task to a slave node configured for that purpose.


