Steps to be followed are as follows:
(1) Create account on GitHub (https://github.com)
(2) Install the GitHub for windows (https://windows.github.com/)
(3) Search for repository "DashboardAutomation" on GitHub.
(4) Fork the repository. 
(5) Download repository to local PC at "D:\Philips" from forked repository.
(5) Download the repository to a local folder. (e.g: D:\Philips\DashboardAutomation).
(6) Add an environment variable name as "Dashboard_Automation". The variable value will be the Path where the repository is created. e.g the value will be "D:\Philips\DashboardAutomation". 
(7) Open the DashboardAuotmation.xlsm. Make the document trusted by checking 'Trust access to VBA project object model' in trust center settings.
(8) Every time when a developer saves the file or closes the Dashboard automation file, Code will be dumped to src folder.
(9) When developer opens the dashboard automation file code will be imported automatically.
(10) Check-in the code to your own reporsitory after each change and send a pull request to main after that.
Note: If excel crashes, then the code is not dumped and lost forever. Hence save code at periodic intervals.

Getting started with coding
(11) Editor opens with Alt + F11
(12) Functionality is split in following files/ modules:

How do I add a new product to the KPI Dashboard
(1) Pre-requisitues:
(2) Code needs to be modified in the following modules:

