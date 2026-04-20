# cloud_resourcemonitoring

📊 Resource Monitoring – Instance Template + MIG + Autoscaling

Using Google Cloud Platform

🧱 Step 1: Create Instance Template
Go to:Navigation Menu → Compute Engine → Instance templates
Click Create Instance Template
Configure:
Name: template-1
Machine type: e2-micro (or default)
Boot disk: keep default (Debian/Ubuntu)
✅ Tick Allow HTTP traffic
Click Create

🧩 Step 2: Create Managed Instance Group (MIG)
Go to:Compute Engine → Instance groups
Click Create Instance Group
Configure MIG:
Name: mig-group
Location type: Zonal
Zone: us-central1-a (or any working zone)
Instance template: select template-1
Autoscaling mode: ON

⚙️ Step 3: Set Autoscaling Policy
Under Autoscaling:
Minimum number of instances: 1
Maximum number of instances: 3 (or any small number)
Autoscaling metric: CPU utilization

Target CPU utilization:60%

🚀 Step 4: Create MIG
Click Create

🔍 Step 5: Verify
Instances will be created automatically
Group will scale based on CPU usage
✅ Final Outcome
Instance template created
Managed Instance Group deployed
Autoscaling set at 60% CPU

📝 What to write
“An instance template was created and used to deploy a Managed Instance Group. Autoscaling was configured based on CPU utilization with a target of 60%.”
