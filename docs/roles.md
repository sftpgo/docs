---
description: "Delegate administration in open-source SFTPGo with roles. Restricted admins can only manage users that share their assigned role."
---

# Roles

Roles can be assigned to users and administrators. Admins with a role are limited administrators, they can only view and manage users with their own role and they cannot have the `*` permission.

Users created by role administrators automatically inherit their role.

Admins without a role are global administrators and can manage all users (with and without a role) and assign a specific role to users.

Groups and virtual folders have no role: they are shared by the users of every role. An administrator with the `manage_groups` or `manage_folders` permission views and edits all groups and folders, and sees the users of every role that use them. The settings it changes in a group or folder apply to every user that uses it, whatever its role.

A role limits which users an administrator manages, not the storage those users reach: an administrator who can add or edit users, or manage groups or folders, sets any home directory, mapped path and storage configuration, endpoints and stored credentials included. Give these permissions only to administrators trusted with all the storage SFTPGo can access, with its credentials and with the cloud identity the SFTPGo process runs with.
