# terraform-aws-ec2
this is our first module

cat <<'EOF' > main.tf
module "ec2" {
  source  = "baltrano/ec2/aws"
  version = "0.0.1"
}

EOF




find ~

