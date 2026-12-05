# Stock Management System

A Django database coursework project modeling investors, company stock prices, purchases, and money transfers. The public repository is most useful as a relational modeling example.

## Read the schema

Start with `Investor`, `Stock`, `Buying`, and `Transactions`. The Django model definitions map onto existing database tables. The `managed = False` declarations leave those tables under external database management. [Django model definitions](Stock_Management_System/Stocks_App/models.py)

The checked-in settings select SQL Server. The application URL configuration exposes the home page, and the template includes commented-out navigation for queries, transactions, and purchases. Those features appear in the project brief. The published app route serves the landing page. [Application routes](Stock_Management_System/Stocks_App/urls.py) · [View](Stock_Management_System/Stocks_App/views.py) · [Template](Stock_Management_System/templates/Index.html)
