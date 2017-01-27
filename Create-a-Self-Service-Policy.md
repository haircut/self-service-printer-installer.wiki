Once your `printer-installer.py` script is uploaded to your JSS, create a policy to make it available to your users.

1. On your JSS, navigate to **Computers > Policies** and click _New_.
2. In the **General** payload enter a _Display Name_ for the policy, eg. "Printer Installer". Ensure the _Enabled_ checkbox is selected. Set an appropriate category. If applicable to your environment, select an appropriate "Site". Since this is a Self Service policy, leave all **Trigger* checkboxes unselected. Set the **Execution Frequency** to "Ongoing" to allow users to add multiple printers whenever they need. To ensure the most up-to-date version of your script is always used, do not select to "Make Available Offline".

    ![Policy Options](https://haircut.keybase.pub/github/self-service-printer-installer/policy-options.png)

3. Configure a **Scripts** payload by clicking "Add" next to your "Printer Installer" script. In the available options for the script, configure any needed parameters (See [Advance Policies](https://github.com/haircut/self-service-printer-installer/wiki/Advanced-Policies) for info on advanced usage). For purposes of this example, we'll leave all parameters blank, which will display all printer queues to the end user.

    ![Policy Scripts](https://haircut.keybase.pub/github/self-service-printer-installer/policy-scripts.png)

4. Navigate to the **Scope** tab and set an appropriate scope. Your needs and environment will determine the best scope to apply here. For this example, we'll just target "All Computers" and "All Users".

5. Navigate to the **Self Service** tab and enable "Make the policy available in Self Service".

    Set the "Button Name" to your preference. The default "Install" should work fine, but it's up to you.

    Set a "Description" and enable "Ensure that users view the description" if you would like.

    Upload or select a pretty icon 🖨 

    Elect to "Feature the policy on the main page" and set your preferred categories as appropriate.

    ![Policy Self Service](https://haircut.keybase.pub/github/self-service-printer-installer/policy-self-service.png)

6. Save your policy and give it a test!