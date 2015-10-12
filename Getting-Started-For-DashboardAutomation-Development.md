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
    i) Sheet1 (UI) : This code contains Functionalities connected to UI, after a click/rollover for any button over UI, this code will be run first. Also all the functions are called from this sheet.
    ii) Thisworkbook : This code contains functions for workbook close/open or enviornment variable and tooltips.
    iii) BoxPlot : this is a module which has a code for BoxPlot generation for revenue. (input files required are the same for all revenue(SAPBW download file and Market Groups file).
    iv) Constants : This module contains all the constant values like ASP values and System codes. From this module all the constants are picked up.
    v) ContractsJoinDropEmailSending: DashboardAutomation.xlsm contains a sheet named "Contracts_Drop-Requirements", in this sheet user requirements are mapped from email address to text body, Written Market and Country data will be filled in a new created sheet and email will be displayed with the attachment to send.
    vi) CTS: 
    vii) Dashboard : This module contains Operating review (KPI_Summary) generation. Different functions are written for all the input files 
    viii) DiffusionRate: Diffusion rate will be calculated using this, To calculate Diffusion rate user must have Product specific data for more than four years. (e.g. Endura SAPBW download data from 2010 to 2015)
    ix) ErrorMessage: All the code/inputfiles and data validation to run the code will be available in this module.
    x) Export_Code : This module contains code to export modules in src folder under the defined variable path.
    xi) HelpMenuUI : Tooltips code is available in this module
    xii) Import_Code : Importing modules from src folder will be done using this module.
    xiii) Revenue : All the Revenue chart generation functions are present in this module.
    xiv) Send_Mail : access to outlook will be done using this module.
    xv) Shared_Drive : Access to shared drive will be done using this function, this is used as a common function for all the modules wherever required to access shared drive.
    xvi) UI : UI functionalities are available in this module.
    xvii) WriteCode: This module contains a code to write code in another file and converting that file into ".xlsm".

 

How do I add a new product to the KPI Dashboard
(1) Pre-requisitues:
(2) Code needs to be modified in the following modules: