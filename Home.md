# Creating a simple custom report in Google Analytics

Product: The Google Merchandise Store.

The Google Merchandise Store is an e-commerce site that sells Google-branded merchandise.

## What are custom reports?
A custom report is a report that you create. You pick the dimensions and metrics and decide how they should be displayed.

## Dimensions and Metrics:

Every report in Analytics is made up of dimensions and metrics.

Dimensions are attributes of your data. For example, the dimension City indicates the city, for example, "Paris" or "New York", from which a session originates. The dimension Page indicates the URL of a page that is viewed.

Metrics are quantitative measurements. The metric Sessions is the total number of sessions. The metric Pages/Session is the average number of pages viewed per session.

There are 4 types of reports: Explorer, Flat Table, Map Overlay, and Funnel:

* Explorer: This is a standard analytics report. Includes a line graph and a data table with dynamic elements like a search/sort option and secondary dimensions.
* Flat Table: A static, sortable table that displays data in rows.
* Map Overlay: A map of the world. Different regions and countries display in darker colors to indicate traffic and engagement volume.
* Funnel: A conversion funnel you define. A funnel is a navigation path (series of web pages) that you expect your website users to follow to achieve website goals.

Steps:

1. Sign in to Google Analytics.


2. Click Customization > Custom Reports > +New Custom Report.

<img width="960" alt="image" src="https://user-images.githubusercontent.com/19198181/219847035-361645e2-0aa1-4632-9491-72c27694b76e.png">


<img width="951" alt="image" src="https://user-images.githubusercontent.com/19198181/219847092-81070ce8-a70a-4549-8063-52ae90c67f04.png">


3. Enter a Title and select a new report type for every tab you add to the report.

<img width="960" alt="image" src="https://user-images.githubusercontent.com/19198181/219847237-f7b967e7-c096-4b69-ac27-c8077c7bcd01.png">

Let's create an Explorer report. In this report, we want to look at how users of different gender and age engage with the website and some insights.

4. In the metric groups select the relevant metrics. Since we want this report to get insights on each user we select "Users". 

We can understand the user engagement by looking at how much time they spend each session and how many pages they view per session. Therefore, let's add Bounce rate, Pages/session, and Average session duration.

* Bounce rate is the percentage of sessions that were not engaged sessions.

* “Pages per Session” refers to a website's total page views divided by the total number of sessions in a given period of time.

* Average session duration’ is a metric that measures the average length of sessions on your website. Google Analytics begins counting a session from the moment a user lands on your site, and continues counting until the session ends (i.e. the user exits the site or is inactive for a predetermined amount of time). By default in Google Analytics, a session can last for up to 30 minutes without a user interacting with your pages.

<img width="953" alt="image" src="https://user-images.githubusercontent.com/19198181/219847934-4bf63b6d-adf7-4981-ba1d-7760b3903ee1.png">

5. As we want to understand engagement for 3 dimensions i.e. Age, Gender and Country, let's add these 3 under Dimensions Drilldowns

<img width="956" alt="image" src="https://user-images.githubusercontent.com/19198181/219848030-11afb5ab-b424-48f9-be70-0a1a9b04e576.png">


6. If you want to apply the report to a specific view, you can select that view under "Views". For now, let's leave it to the Master view.

<img width="947" alt="image" src="https://user-images.githubusercontent.com/19198181/219848066-2cab4054-d96c-4113-9dda-41fac806a246.png">

Our custom report is ready!

<img width="960" alt="image" src="https://user-images.githubusercontent.com/19198181/219848143-670ce854-40f3-43d4-803e-7302c291faa7.png">


resources: 

* https://support.google.com/analytics/answer/1151300?hl=en#zippy=%2Cin-this-article%2Cclick-to-expand-and-learn-more-about-the-report-types

* https://support.google.com/analytics/answer/1033861?hl=en#zippy=%2Cin-this-article

Report:

[Analytics 1 Master View Engagement by Age, Country and Gender 20230210-20230216.pdf](https://github.com/Rakeshvd/Creating-a-simple-custom-report-in-Google-Analytics/files/10773618/Analytics.1.Master.View.Engagement.by.Age.Country.and.Gender.20230210-20230216.pdf)

