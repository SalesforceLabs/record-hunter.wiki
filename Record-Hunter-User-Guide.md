# Overviews
Record Hunter is a robust Salesforce package developed to enhance the search and management of Salesforce records. It provides users with a highly customizable interface to quickly locate and interact with specific records, significantly improving operational efficiency.

## Key Features
* **Customizable Search Screens**: Record Hunter allows administrators to create custom search screens within Salesforce, enabling users to search for any records across objects without the need for complex queries.
* **Related Records Display**: Users can view and update related records on the same screen, eliminating the need to navigate between pages. This boosts productivity by streamlining workflows.
* **Advanced Filters and Search Logic**: Administrators can set up advanced search filters and logic, enabling highly targeted searches based on various criteria.
* **Lightning-Ready**: Built to integrate seamlessly with Salesforce Lightning, Record Hunter enhances the modern Salesforce experience, ensuring compatibility with future platform updates.

## Benefits
* **Time-Saving**: By providing custom search layouts and related records on the same page, Record Hunter reduces time spent navigating through different records.
* **Enhanced User Experience**: The ability to perform actions like record editing or viewing related details directly from search results boosts the overall Salesforce user experience.
* **No-Code Customization**: Even non-developers can easily configure search screens and related record settings, thanks to Record Hunter’s no-code interface.

## Use Cases
* **Sales Teams**: Sales teams can quickly search for opportunities or accounts, update records, and view relevant details such as related contacts or activities, all from a single screen.
* **Customer Support**: Customer service reps can search for cases, view related customer details, and update records in real-time without switching between screens, improving case resolution time.
* **Data Management**: Data managers and admins can streamline the process of updating and managing large datasets by using bulk-edit functionalities within search results.


# Installation

To use Record Hunter, you first need to install the package in your Salesforce organization.  
Go to the [Record Hunter AppExchange page](https://appexchange.salesforce.com/appxListingDetail?listingId=a0N3A00000FR4jTUAT) and click the `Get It Now` button.  
Log in to your target organization and follow the on-screen instructions to complete the installation.

# Quick Start

Once the installation is complete, you can add Record Hunter to a page and verify its functionality.  
To do this, drag and drop the Record Hunter components onto any page. Follow the steps below to check the basic setup.

## 1. Create an Application Page

1. Click the gear icon in the top-right corner to open `Setup`.
1. Go to `User Interface > Lightning App Builder`.
1. Click `New`.
1. Select `App Page` and click `Next`.
1. Enter `Record Hunter` as the label and click `Next`.
1. Choose `Header and Left Sidebar` and click `Next`.
1. Click `Save`.
1. Click `Activate`.
1. In the Lightning Experience tab, select the Lightning App (e.g., Sales) where you want to add the page.
1. Click `Add Page to App`, then click `Next`.
1. Return to the Setup screen by clicking the Back (Left Arrow) button in the top-left corner.

## 2. Add Components in the App Builder

1. Open the Lightning App (e.g., Sales) where you added the Record Hunter page from the App Menu in the top-left corner.
1. Open the Record Hunter page from the tab list (refresh the page if it doesn’t appear).
1. Click the gear icon and select `Edit Page`.
1. In the left search box, type `RHG`.
1. Drag `RHG - Search`, `RHG - Filter`, and `RHG - Action Buttons` into the Left Sidebar area.
1. Drag `RHG - List` into the Main Contents area.
1. Click `Save` in the top-right corner.
1. Return to the Record Hunter page by clicking the Back (Left Arrow) button.

## 3. Verify Functionality

1. Click the `Search` button on `RHG - Action Buttons` component.
1. The search will run, and opportunities will appear in `RHG - List` component.
1. Experiment with different search criteria to see how the results change.

By following these steps, you can easily add powerful search features using Record Hunter.