<div align="center">
  <img width="300" src="https://raw.githubusercontent.com/HiThere157/Ad-Tools/main/public/icon.svg">
</div>

# Getting Started
Welcome to the Ad Tools wiki! This wiki will help you get started with Ad Tools and help you with any issues you may have.
For more information on how to use Ad-Tools and more detailed information on the features, visit the [Usage](https://github.com/HiThere157/Ad-Tools/wiki/Usage) page.

## Installation
Download the latest release from the [Releases](https://github.com/HiThere157/Ad-Tools/releases) page.
The `ActiveDirectory` and `AzureAD` Powershell Modules are required. For more information, visit the [Installation Instructions](https://github.com/HiThere157/Ad-Tools/wiki/Installation).


## Advanced Usage
To start Ad-Tools with other users than the current user, it is required that Ad-Tools was installed for all users on the machine. If Ad-Tools was installed for the current user only, it is not possible to start Ad-Tools with other users.

To Launch Ad-Tools as a different user, use `Shift + Right Click` on the Ad-Tools executable and select `Run as different user`.

<div align="center">
  <img width="275" src="https://github.com/HiThere157/Ad-Tools/assets/50298235/5a06861b-71d5-4a4e-a741-8f3d33ec9c73">
</div>

## Configuration
After the first start, Ad-Tools will fetch all available domains, alternatively they can be configured in the `Settings` tab. No further configuration is required.

<div align="center">
  <img width="375" src="https://github.com/HiThere157/Ad-Tools/assets/50298235/f780b575-0248-44ae-bf40-194776bfeab4">
</div>

# Auto-Update
By default, Ad-tools will check for updates on startup. Alternatively, you can check for updates manually in the `Update-Manager`. If an update is available, it will be downloaded in the background and installed on the next startup.

<div align="center">
  <img width="675" src="https://github.com/HiThere157/Ad-Tools/assets/50298235/3735da8e-4385-4bc7-b9b7-83addd004e50">
</div>
<br>

>The AzureAD Module or the RSAT Tools will not be updated automatically. The Update-Manager will only show if those modules are installed successfully.