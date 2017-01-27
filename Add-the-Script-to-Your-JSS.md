After [Generating the Installer Script](https://github.com/haircut/self-service-printer-installer/wiki/Generating-the-Installer-Script) you must upload it to your JSS.

1. After logging in to your JSS, navigate to **Settings > Computer Management > Scripts** and click **New**.
2. In the **General** tab, enter a _Display Name_ (eg. "Printer Installer"). Select a _Category_, and enter any _Information_ and _Notes_ you desire.
3. In the **Script** tab, paste in the contents of your generated `printer-installer.py` script.
4. In the **Options** tab, set the _Priority_ to "Before", then enter the following _Parameter Labels_:

    **Parameter 4:** "Pre-Selected Queue"

    **Parameter 5:** "Filter Key"

    **Parameter 6:** "Filter Value"

    ![Script Setup](https://haircut.keybase.pub/github/self-service-printer-installer/JAMF-script-setup.png)

5. Save the script.

You can now include the script in your policies.