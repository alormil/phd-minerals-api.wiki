# High level project plan #

Here is what this project will be doing :

1. ~~Script that will parse PHD Minerals website for all relevant links => These links will be stored in Redis.~~

2. ~~We will find the proper DB format for products, types and regions.~~ 

3. ~~Create a RESTful API that will allow to GET, POST, PUT & DELETE each of these products, types and region~~

4. Create script that uses REST API in order to populate all data (Products,Types,~~Regions~~)

5. Write test cases using Mocha in order to cover REST API and scraping scripts

6. Integrate test cases with Code Ship CI tool

7. Use Jade or React JS in order to Render the following products pages => 
   - Listing + Filters (price, type, size, region, name )  
   - Search
   - Categories

8. Deploy code to Digital Ocean

9. Scan Redis links in order to update DB using RESTful API

10. Generate other static pages after scraping them

11. Create DB for Users

12. Create RESTful API in order to GET, POST, PUT & DELETE each users

13. Integrate Checkout payments using Stripe

14. Integrate Wishlist feature

15. Integrate CMS that allows to update products