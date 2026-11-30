---
lab:
  title: 'Lab 1: Create a canvas app from data'
  module: 'Module 1: Get started with Power Apps canvas apps'
  description: In this lab you will design and build a canvas app from an existing data source.
  duration: 20 minutes
  level: 100
  islab: true
---

# Practice Lab 1 – Create a canvas app from data

In this lab you will design and build a canvas app from an existing data source.

## What you will learn

- How to create Power Apps canvas apps from data and with Copilot
- How to connect to Excel using OneDrive for Business as a data source

## High-level lab steps

- Create a canvas app from data
- Test the app
- Create a canvas app with Copilot
  
## Prerequisites

- Must have completed **Lab 0: Validate lab environment**

## Detailed steps

## Exercise 1 – Get the data

### Task 1.1 - Download the Excel spreadsheet

1. In a web browser, navigate to [CoffeeMachineData.xlsx](https://github.com/MicrosoftLearning/PL-7001-Create-and-manage-canvas-apps-with-Power-Apps/blob/master/Allfiles/Labs/CoffeeMachineData.xlsx) at `https://github.com/MicrosoftLearning/PL-7001-Create-and-manage-canvas-apps-with-Power-Apps/blob/master/Allfiles/Labs/CoffeeMachineData.xlsx`.

1. Select the **Download raw file** button to download the Excel workbook.

    ![Screenshot of Raw download icon in GitHub.](../media/raw-download.png)

### Task 1.2 Upload to OneDrive for Business

1. In the [Power Apps maker portal](https://make.powerapps.com) select the **App launcher** in the top left of the browser window and then select **OneDrive**.

    ![Screenshot of OneDrive icon.](../media/select-onedrive.png)

1. If prompted, select **Your OneDrive is ready**.

1. Select **+ Create or upload** and then select **Files upload**

    ![Screenshot of OneDrive file upload.](../media/select-onedrive-upload.png)

1. Browse to the **Downloads** folder, select the **CoffeeMachineData.xlsx** file, and then select **Open**.

1. Select **My files** and verify that CoffeeMachineData.xlsx has been uploaded.

## Exercise 2 – Build a canvas app from data

### Task 2.1 - Create the app

1. Navigate to the Power Apps Maker portal `https://make.powerapps.com`

1. Make sure you are in the **lab environment** you selected in Lab 0.

1. Select **+ Create** from the left navigation pane.

1. Select the **Excel Online (Business)** tile under **Start from data**.

    ![Screenshot of Start from data tile.](../media/start-from-data.png)


1. An **Excel Online (Business)** connection will automatically be created after a short delay.

1. Expand **OneDrive for Business** under **Select the table**.

1. Expand **OneDrive**.

1. Expand the **CoffeeMachineData.xlsx** Excel file.

1. Select the **CoffeeMachines** table.

    ![Screenshot of CoffeeMachines table's identity column.](../media/coffeemachines-table.png)

1. Select **Create app**.

1. If the **Welcome to Power Apps Studio** pop-up dialog is displayed, select **Don't show me this again** and select **Skip**.

1. Wait for the app to be built.

    ![Screenshot of the Main screen of the Coffee Machines app.](../media/coffee-machines-app.png)

1. Select **Save** in the top-right of the Power Apps Studio, enter `Coffee Machines App` for **Name**, and then select **Save**.

### Task 2.2 - Test the app

1. Select the **Preview the app (F5)** icon in the top-right of the Power Apps Studio.

1. Select any machine in the gallery. This displays details of the machine in the form.

1. Select the **Edit** icon at the top right of the app.

1. Change the **Machine Price** and select the **Tick** icon at the top right of the app.

1. Select the **+ New** icon at the top left of the app.

1. Enter `abcde` for Machine ID.

1. Enter `Demo Machine` for **Machine Name**.

1. Enter `999` for **Machine Price**.

1. Select the **Tick** icon at the top right of the app.

1. Select **Edit** in the upper right corner to close the preview mode.

1. If the **Did you know?** pop-up dialog is displayed, select **Don't show me this again** and select **Ok**.

1. Select the **<- Back** button from the top left of the command bar, and select **Leave** to exit the app.

## Exercise 3 – Build a canvas app with Copilot

### Task 3.1 - Create the app

1. Navigate to the Power Apps Maker portal `https://make.powerapps.com`

1. Make sure you are in the **lab environment** you selected in Lab 0.

1. Select **Apps** from the left navigation pane.

1. Select the **+ New app** dropdown, and then **Start with Copilot**.

1. Under **Get started with Copilot** dialog, enter the following: `Assign coffee repairs to technicians per customer request`.

    ![Screenshot of copilot prompt.](../media/copilot-prompt.png)

1. Select the **Table options** icon and select **One table**..

    ![Screenshot of copilot table options.](../media/copilot-table-options.png)

1. Select **Generate**.

   Copilot will begin to build a table structure to support your application.

> [!IMPORTANT]
> When using generative AI, you will not always get the same exact results. It is possible that your table will not exactly match the table created for another student.

8. Select the **Commands (...)** next to the table and select **View data**.

    ![Screenshot of copilot table.](../media/copilot-table-view-data.png)

1. Review the table

    ![Screenshot of copilot table.](../media/copilot-table.png)

1. Once you are happy with your table, select the **Save and open app** button.

1. If necessary, On the **Done working?** screen, select **Don’t ask me again**, and select the **Save and open app** button.

1. Wait for the app to finish building.

    ![Screenshot of app by by copilot.](../media/copilot-app.png)

1. Select **Save** in the top-right of the Power Apps Studio, enter `Coffee Machine Repairs App` for **Name**, and then select **Save**.

1. Select the **<- Back** button from the top left of the command bar, and select **Leave** to exit the app.

1. Select **Apps** from the left navigation pane of the Power Apps maker portal. The **Coffee Machine Repairs App** should be listed.
