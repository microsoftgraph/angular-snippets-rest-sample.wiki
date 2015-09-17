1. In the [Azure Management Portal](https://manage.windowsazure.com/),
select the **Active Directory** tab and an Office 365 tenant.
2. Select the **Applications** tab and click the application that you want to configure.
3. In the **permissions to other applications** section, add the **Office 365 unified API (preview)** application.
4. For the **Office 365 unified API (preview)** application add the following permissions:
   * Read sign-in user's files
   * Read and write sign-in user's calendars
   * Send mail as signed-in user
   * Read signed-in user's mail 
   * Read and write directory data
   * Read all users' full profiles
   * Read and write signed-in user's profile
   * Read signed-in user's contacts
   * Access directory as the signed-in user.
5. Save the changes.