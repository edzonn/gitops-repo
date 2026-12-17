# Terraform in 2 Hours: Basic to Intermediate

A hands-on lesson plan. The demo runs entirely on your laptop, with no cloud account or cost.

## Agenda

| Time | Topic |
|---|---|
| 0:00–0:15 | Concepts and setup |
| 0:15–0:40 | Demo 1: first resource and workflow |
| 0:40–1:05 | Variables, outputs, locals, dependencies |
| 1:05–1:30 | Loops and modules |
| 1:30–1:45 | State and team practices |
| 1:45–2:00 | Exercise and recap |

## 1. Concepts and setup

Terraform is **infrastructure as code**: you describe what you want, and Terraform works out how to get there.

- **Provider:** a plugin that talks to a platform (AWS, Azure, local files).
- **Resource:** something Terraform creates and manages.
- **Data source:** something Terraform only reads.
- **State:** Terraform's record of what it manages.
- **Module:** a reusable folder of Terraform code.

Install Terraform from the official HashiCorp install page, then check it with `terraform version`. You need version 1.5 or later, and internet access to download providers.

## 2. Demo 1: first resource and workflow

Create an empty folder `tf-demo` with a file `main.tf`:

```hcl
terraform {
  required_version = ">= 1.5"
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }
}

resource "random_pet" "name" {}

resource "local_file" "hello" {
  filename = "${path.module}/output/hello.txt"
  content  = "Hello from ${random_pet.name.id}\n"
}
```

Run the core workflow:

```bash
terraform init      # download providers
terraform fmt       # format code
terraform validate  # check syntax
terraform plan      # preview changes
terraform apply     # make changes (type yes)
```

**Try this:** run `apply` again (no changes). Then delete `output/hello.txt` and run `plan`: Terraform notices and offers to recreate it.

## 3. Variables, outputs, locals, dependencies

Add a file `variables.tf`:

```hcl
variable "environment" {
  type    = string
  default = "dev"

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "Use dev, test, or prod."
  }
}
```

Add to `main.tf`:

```hcl
locals {
  prefix = "${var.environment}-${random_pet.name.id}"
}

resource "local_file" "config" {
  filename = "${path.module}/output/${local.prefix}.conf"
  content  = "env=${var.environment}\n"
}

output "config_path" {
  value = local_file.config.filename
}
```

Run `terraform apply -var="environment=test"`. You can also put values in a `terraform.tfvars` file.

**Dependencies:** referencing `random_pet.name.id` tells Terraform to create the pet name first. Use `depends_on` only when there is a hidden dependency with no reference.

## 4. Loops and modules

Create `modules/service/main.tf`:

```hcl
variable "name" { type = string }
variable "port" { type = number }
variable "out_dir" { type = string }

resource "local_file" "this" {
  filename = "${var.out_dir}/${var.name}.json"
  content  = jsonencode({ name = var.name, port = var.port })
}

output "path" {
  value = local_file.this.filename
}
```

Add to the root `main.tf`:

```hcl
module "service" {
  source   = "./modules/service"
  for_each = { web = 80, api = 8080 }

  name    = each.key
  port    = each.value
  out_dir = "${path.module}/output"
}

output "service_paths" {
  value = [for s in module.service : s.path]
}
```

Run `terraform init` again (new module), then `apply`.

**for_each vs count:** prefer `for_each` for named items. With `count`, removing an item from the middle of a list shifts the indexes and can recreate resources.

## 5. State and team practices

```bash
terraform state list
terraform state show random_pet.name
```

- Never edit `terraform.tfstate` by hand, and never commit it to Git. It can contain secrets.
- Teams should use a **remote backend** with locking, such as HCP Terraform, S3, or Azure Storage.
- Commit `.terraform.lock.hcl` so everyone gets the same provider versions.
- Ignore `.terraform/`, `*.tfstate*`, and any `.tfvars` files that hold secrets.
- Review every plan, especially lines marked destroy or replace.
- To adopt existing infrastructure, look at `import` blocks.

## 6. Exercise and recap

Ask your colleague to do these without copying:

1. Add a `worker` service on port 9000.
2. Add an `owner` variable and include it in the config file.
3. Output a map of service name to file path.
4. Remove `api` and explain the plan before applying.

Answer for task 3:

```hcl
output "service_map" {
  value = { for name, s in module.service : name => s.path }
}
```

**Check understanding:** What does `plan` do? Why does state matter? When would you write a module?

Finish with `terraform destroy` to clean up.

**Next step:** repeat the same patterns with a real cloud provider in a sandbox account.
