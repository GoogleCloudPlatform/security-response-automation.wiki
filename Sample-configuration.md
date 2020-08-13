```
# SRA Config file example.
# DO NOT CHANGE THE STRUCTURE OR THE INDENTATION OF THIS DOCUMENT.
# All automations are in monitor mode (dry_run: true) enable the one you want.
# Replace YOUR-ORGANIZATION-ID and YOUR-FOLDER-ID with the values used in the terraform script.
# The excludes section:
#          excludes:
#            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/projects/YOUR-PROJECT-TO-EXCLUDE
# It can be removed if all the projects inside the folder are to be affected by SRA.
apiVersion: security-response-automation.cloud.google.com/v1alpha1
kind: Remediation
metadata:
  name: router
spec:
  parameters:
    # Event threat detection findings.
    # https://cloud.google.com/security-command-center/docs/how-to-use-event-threat-detection
    etd:
      bad_ip:
        # Create a snapshot of all the disks in a GCE instance.
        - action: gce_create_disk_snapshot
          # The `target` and `exclude` arrays accepts an ancestry pattern that is compared against the incoming project. 
          # The target and exclude patterns are both considered however the excludes takes precedence. 
          # The ancestry pattern allows you to specify granularity at the organization, folder and project levels.
          target:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/*
          excludes:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/projects/YOUR-PROJECT-TO-EXCLUDE
          properties:
            # If dry_run: true, runs in monitor mode where changes are only logged and not performed.
            dry_run: true
            # Bad Ip specific comfiguration.
            # THIS PART IS OPTIONAL
            gce_create_snapshot:
              # A project and zone can be configured so that the snapshot,
              # created in the project where the GCE instance exist, can copied to another project.
              # the service account used in SRA must be granted manually
              # the role "Compute Admin" in this project.
              # if you are using turbinia this must be the
              # project where turbinia is installed.
              target_snapshot_project_id: target-projectid
              target_snapshot_zone: us-central1-a
              # uncomment only if you are using turbinia https://github.com/google/turbinia
              #output:
              #  - turbinia
              #turbinia:
              #  project_id: turbinia-project
              #  topic: turbinia-topic
              #  zone: us-central1-a
      anomalous_iam:
        # THIS AUTOMATION WORKS ONLY ON PROJECTS
        - action: iam_revoke
          target:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/*
          excludes:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/projects/YOUR-PROJECT-TO-EXCLUDE
          properties:
            dry_run: true
            # IAM Anomalous Grant specific comfiguration
            anomalous_iam:
              # list of allowed domains
              allow_domains:
                - google.com
      ssh_brute_force:
        # Will act upon the firewall configuration
        - action: remediate_firewall
          target:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/*
          excludes:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/projects/YOUR-PROJECT-TO-EXCLUDE
          properties:
            dry_run: true
            # SSH Brute Force specific comfiguration
            open_firewall:
              # must be one of `disable`, `delete`, `block_ssh` or `update_source_range`
              # `disable` Will disable the firewall, it means it will not delete the firewall but the firewall rule will not be enforced on the network.
              # `delete` will delete the firewall rule.
              # `block_ssh` will block SSH connections from the ofending IPs
              # `update_source_range` will use the `source_ranges` to update the source ranges used in the firewall.
              remediation_action: block_ssh
              # If the `remediation_action` is `update_source_range` the list of IP ranges in CIDR notation to replace the current `0.0.0.0/0` range.
              # uncomment if you are using update_source_range
              #source_ranges:
              #  - 10.128.0.0/9
    # Security Health Analytics findings
    # https://cloud.google.com/security-command-center/docs/how-to-use-security-health-analytics
    # See https://cloud.google.com/security-command-center/docs/how-to-remediate-security-health-analytics-findings
    # and automations.md to get details on the types of findings and the remediation actions
    sha:
      public_bucket_acl:
        - action: close_bucket
          target:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/*
          excludes:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/projects/YOUR-PROJECT-TO-EXCLUDE
          properties:
            dry_run: true
      bucket_policy_only_disabled:
        - action: enable_bucket_only_policy
          target:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/*
          excludes:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/projects/YOUR-PROJECT-TO-EXCLUDE
          properties:
            dry_run: true
      public_sql_instance:
        - action: close_cloud_sql
          target:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/*
          excludes:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/projects/YOUR-PROJECT-TO-EXCLUDE
          properties:
            dry_run: true
      ssl_not_enforced:
        - action: cloud_sql_require_ssl
          target:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/*
          excludes:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/projects/YOUR-PROJECT-TO-EXCLUDE
          properties:
            dry_run: true
      sql_no_root_password:
        - action: cloud_sql_update_password
          target:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/*
          excludes:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/projects/YOUR-PROJECT-TO-EXCLUDE
          properties:
            dry_run: true
      public_ip_address:
        - action: remove_public_ip
          target:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/*
          excludes:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/projects/YOUR-PROJECT-TO-EXCLUDE
          properties:
            dry_run: true
      open_firewall:
        - action: remediate_firewall
          target:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/*
          excludes:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/projects/YOUR-PROJECT-TO-EXCLUDE
          properties:
            dry_run: true
            # Open_firewall specific comfiguration
            open_firewall:
              # must be one of `disable`, `delete` or `update_source_range`
              # `disable` Will disable the firewall, it means it will not delete the firewall but the firewall rule will not be enforced on the network.
              # `delete` Will delete the firewall rule.
              # `update_source_range` will use the `source_ranges` to update the source ranges used in the firewall.
              remediation_action: disable
              # If the `remediation_action` is `update_source_range` the list of IP ranges in CIDR notation to replace the current `0.0.0.0/0` range.
              # uncomment if you are using update_source_range
              #source_ranges:
              #  - 10.128.0.0/9
      bigquery_public_dataset:
        - action: close_public_dataset
          target:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/*
          excludes:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/projects/YOUR-PROJECT-TO-EXCLUDE
          properties:
            dry_run: true
      audit_logging_disabled:
        - action: enable_audit_logs
          target:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/*
          excludes:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/projects/YOUR-PROJECT-TO-EXCLUDE
          properties:
            dry_run: true
      web_ui_enabled:
        - action: disable_dashboard
          target:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/*
          excludes:
            - organizations/YOUR-ORGANIZATION-ID/folders/YOUR-FOLDER-ID/projects/YOUR-PROJECT-TO-EXCLUDE
          properties:
            dry_run: true