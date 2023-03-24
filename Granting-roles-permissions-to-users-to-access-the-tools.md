You can derive user permissions from incoming attributes.  This is done with Identity provider mappers.  Feel free to reach out to help@trustmarkinitiative.org for help with that, or review Keycloak documentation for details on how to configure mappers.

If the number of users that will be using the tools is small, it's usually easiest to just manage Trustmark Tool permissions within Keycloak by assigning roles and/or groups to users.

Quick steps to assign a user to a group:
1. Make sure you are in trustmark realm
1. Click ``Users`` on the left
1. Find the user in the list and open their page.
> **TIP** - You may need to use the search feature to find them, even with a small number of human users, Keycloak creates numerous service accounts associated with clients, so the list of users can get very large.
1. Click the ``Groups`` button
1. Click ``Join Group``, choose the group(s) to join, and click ``Join``
> **TIP** - The Trustmark Realm comes with one pre-defined Super Admins group for individuals that should be admins within all tools.

Quick steps to assign roles to a user:
1. Make sure you are in trustmark realm
1. Click ``Users`` on the left
1. Find the user in the list and open their page.
1. Click the ``Role mapping`` button
1. Click ``Assign role``, choose the role(s) to assign this user, and click ``Assign``
> **TIP** - There are many roles associated with the tools, so the list of roles has multiple pages.

Quick overview of the main roles (all of this information should be available within Keycloak under the ``Realm roles`` section):
* tpat-admin - Administrators of the Trust Policy Authoring Tool need this role.
* tat-admin - Administrators of the Trustmark Assessment Tool need this role.
* tbr-admin - Administrators of the Trustmark Binding Registry need this role.
* trpt-admin - Administrators of the Trustmark Relying Party Tool need this role.
* tat-contributor - Individuals that will perform assessments within the Trustmark Assessment Tool
* tat-viewer - Individuals that can review reports within the Trustmark Assessment Tool
- tbr-org-admin - Individuals that can manage all data about a specific organization within the Trustmark Binding Registry

There are also two feature based roles that are needed depending on everything you are doing with your tools, these are part of the Super Admin group:
* tf-oidc-administrator - If you are adding clients to your TBR or TRPT that communicate with the API Protected TATs and TBRs, you need this role.
* tf-email-admin - This is needed if you are configuring a tool to send e-mail.

