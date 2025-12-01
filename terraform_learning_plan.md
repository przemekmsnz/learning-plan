# Terraform Learning Plan: From Beginner to Proficient

This plan is designed to take you from the fundamentals of Infrastructure as Code (IaC) to being proficient in provisioning and managing resources on both AWS and Azure using Terraform.

---

### **Phase 1: The Core Concepts (1 Week)**

This phase is essential. You must understand these fundamentals before writing any provider-specific code. The goal is to master the core Terraform workflow.

- [ ] **Understand Infrastructure as Code (IaC):**
  - [ ] Research the "what" and "why" of IaC.
  - [ ] Learn the difference between declarative ("what I want") vs. imperative ("how to do it") approaches. Terraform is declarative.
- [ ] **Installation & Setup:**
  - [ ] Install the Terraform CLI on your machine.
  - [ ] Install the AWS CLI and Azure CLI, and configure them with credentials for your respective accounts.
- [ ] **Learn the Core Workflow:**
  - [ ] **`terraform init`**: Initialize a new or existing Terraform configuration, which downloads the necessary provider plugins.
  - [ ] **`terraform plan`**: Preview the changes Terraform will make to your infrastructure. *Always run this before applying.*
  - [ ] **`terraform apply`**: Execute the plan to create or update your infrastructure.
  - [ ] **`terraform destroy`**: Tear down all resources managed by the configuration.
- [ ] **Master HCL (HashiCorp Configuration Language) Syntax:**
  - [ ] **Providers:** Declare the cloud you want to interact with (e.g., `aws`, `azurerm`).
  - [ ] **Resources:** Define an infrastructure object (e.g., `aws_s3_bucket`, `azurerm_resource_group`).
  - [ ] **Input Variables:** Learn to use `variables.tf` to parameterize your code (e.g., passing in a region or instance size).
  - [ ] **Output Values:** Use `outputs.tf` to export important attributes of your created resources (e.g., a database endpoint or a Kubernetes cluster name).
- [ ] **Understand State:**
  - [ ] Learn what the `terraform.tfstate` file is and why it's crucial for mapping your code to real-world resources.
  - [ ] Create a `.gitignore` file to **never** commit the local state file to source control.

---

### **Phase 2: Provisioning Basic AWS Resources (1-2 Weeks)**

Apply your foundational knowledge to a real cloud provider. We'll start with AWS as it's a common first step.

- [ ] **Configure the AWS Provider:** Set up your `main.tf` to use the `aws` provider and specify a region.
- [ ] **Provision Your First Resource (Storage):**
  - [ ] Define an `aws_s3_bucket` resource. Remember that bucket names must be globally unique.
  - [ ] Add an `aws_s3_bucket_public_access_block` to ensure it remains private.
  - [ ] Run `plan` and `apply`, then verify the bucket's creation in the AWS Console.
- [ ] **Provision a Database with Networking:**
  - [ ] First, define networking resources: `aws_vpc`, `aws_subnet`, and `aws_security_group`.
  - [ ] Define an `aws_db_instance` (e.g., for PostgreSQL) within your VPC's subnets.
  - [ ] Use the security group to allow inbound traffic on port 5432 only from within the VPC.
  - [ ] Use input variables for the database username and password (for now, you can use `default` values, but note that secrets should be handled more securely in production).
  - [ ] Output the `address` of the database instance.

---

### **Phase 3: Managing Complexity with Modules (1 Week)**

Writing everything in one file doesn't scale. Modules are how you create reusable, composable, and maintainable Terraform code.

- [ ] **Understand Module Basics:**
  - [ ] Learn the structure of a Terraform module.
  - [ ] Understand the concept of a "root module" (your main configuration) calling "child modules".
- [ ] **Use a Public Module from the Registry:**
  - [ ] Find and use the official `terraform-aws-modules/vpc/aws` module to create a production-grade VPC. This replaces the manual VPC resources from the previous phase.
  - [ ] Learn how to pass variables to the module and use its outputs.
- [ ] **Create Your Own Module:**
  - [ ] Create a new directory (e.g., `modules/s3-bucket`).
  - [ ] Move your S3 bucket resource definitions into this new directory.
  - [ ] Create `variables.tf` and `outputs.tf` files within the module to define its interface.
  - [ ] In your root `main.tf`, call your local module to create the bucket. This exercise teaches you how to structure reusable components.

---

### **Phase 4: Advanced AWS - Provisioning Kubernetes (EKS) (1 Week)**

This is a complex task that combines all your skills. Manually creating an EKS cluster is difficult, making it a perfect use case for a high-quality Terraform module.

- [ ] **Provision an EKS Cluster:**
  - [ ] Use the official `terraform-aws-modules/eks/aws` module.
  - [ ] Configure the module to deploy a cluster into the VPC you created in the previous phase.
  - [ ] Define a managed node group, specifying instance types and scaling configuration (`min_size`, `max_size`, `desired_size`).
- [ ] **Connect and Verify:**
  - [ ] The EKS module provides an output to configure `kubectl`. Use this command to connect your local `kubectl` to the newly created cluster.
  - [ ] Run `kubectl get nodes` to verify that your worker nodes have successfully joined the cluster.
- [ ] **Destroy the Cluster:** Be sure to run `terraform destroy` when you are finished, as EKS clusters can be expensive.

---

### **Phase 5: Multi-Cloud - Provisioning Azure Resources (1-2 Weeks)**

The true power of Terraform is its cloud-agnostic workflow. Now, apply the same concepts to Microsoft Azure.

- [ ] **Configure the Azure Provider:**
  - [ ] In a new project, set up your `main.tf` to use the `azurerm` provider.
  - [ ] Define an `azurerm_resource_group` to contain all your resources.
- [ ] **Provision Equivalent Resources on Azure:**
  - [ ] **Storage:** Create an `azurerm_storage_account` and an `azurerm_storage_container`.
  - [ ] **Database:** Create an `azurerm_mssql_server` and an `azurerm_mssql_database`.
  - [ ] **Kubernetes (AKS):** Define an `azurerm_kubernetes_cluster` resource, including its `default_node_pool` configuration.
- [ ] **Connect and Verify AKS:**
  - [ ] Use the Azure CLI (`az aks get-credentials`) to configure `kubectl` to connect to your AKS cluster.
  - [ ] Run `kubectl get nodes` to verify the cluster is running.

---

### **Phase 6: Production Best Practices (Ongoing)**

Transition from learning to production-readiness by adopting professional best practices.

- [ ] **Remote State Management:**
  - [ ] Stop using local state files. Configure a remote backend to store your state file securely and facilitate team collaboration.
  - [ ] For AWS, use an **S3 bucket** for storage and a **DynamoDB table** for state locking.
  - [ ] For Azure, use an **Azure Storage Account** (which provides native state locking).
- [ ] **Project Structure:**
  - [ ] Research and implement standard Terraform project structures that separate environments (e.g., `dev`, `staging`, `prod`).
- [ ] **Secrets Management:**
  - [ ] Learn strategies for managing secrets (like database passwords and API keys) outside of version control. Look into using services like AWS Secrets Manager or Azure Key Vault.
- [ ] **Further Learning:**
  - [ ] Explore tools like `Terragrunt` for keeping your backend configuration DRY (Don't Repeat Yourself).
  - [ ] Learn about Terraform Cloud and Terraform Enterprise for advanced collaboration and governance features.
