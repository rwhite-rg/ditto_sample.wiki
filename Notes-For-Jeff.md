# Synopsis

This article is designed to give Jeff (from Ditto Music) the proper information for how to exercise this code and work with it.  I spent 4 hours (plus breaks, like lunch and dinner) on this - just a little over what's recommended.  I cut myself off there or I'd have gone nuts!

# Summary

Basically, you'd have to either:

1. Set up Homestead (for Laravel)
1. Clone code inside Homestead code directory
1. Change .env file in code checkout to point to DB set up in Homestead
1. SSH into Homestead box
1. From the code directory checkout, run:
    `php artisan migrate:fresh --seed`
    * This will create the database tables and populate them with the sample data included with the specifications
1. Run either from Postman or from browser the following URLs (based on my alias for the code URL, ditto-sample.test):
    * http://ditto-sample.test/api/dp-contracts/1?date=2012-03-01
    * http://ditto-sample.test/api/dp-contracts/2?date=2012-04-01
    * http://ditto-sample.test/api/dp-contracts/2?date=2012-12-27
1. Compare each of the results above to the Test Scenarios detailed in the specifications

...or:

1. Clone code to local machine
1. Set up locally installed web server to point to public directory of code checkout (optionally,set /etc/hosts file to alias the website to look nicer in browser or Postman)
1. Change .env file in code checkout to point to DB set up in Homestead
1. From the code directory checkout (assuming you have PHP installed on your local machine), run:
    `php artisan migrate:fresh --seed`
1. Run either from Postman or from browser the following URLs (based on my alias for the code URL):
    * http://ditto-sample.test/api/dp-contracts/1?date=2012-03-01
    * http://ditto-sample.test/api/dp-contracts/2?date=2012-04-01
    * http://ditto-sample.test/api/dp-contracts/2?date=2012-12-27
1. Compare each of the results above to the Test Scenarios detailed in the specifications

# Details

Normally, I'd go into the details for each of the steps listed in the summary, but I've decided to write about the things I learned during this sample as well as the changes that I'd make to further develop this solution.  Also, I went a little overboard, including starting to wire up all of the resources for CRUD operations in a RESTful interface.  I got most of the way through the ArtistController when I had the suspicion that I was falling outside of scope - sure enough!  I was going overboard! :)

## Things learned during this sample development

* how to set up complex seeders
* setting up relationships in Models to take advantage of Eloquent better (from scratch, that is, and not from anyone else's example)
* formatting model output in the controller
* handling nested where clauses via closures in Eloquent (again, from scratch)
* following multiple relationship methods through Models in Eloquent

## Things I wish I could do if I had more time

* set up Repository layer to offload data logic polluting the Controller (making it hard to read)
* redesign Controller layer to be a little more domain-driven (ie, using ubiquitous language)
* set up a Formatter class (with interface)
    * bind interface for Formatter to IoC Container
    * inject Formatter and resolve based on how I want to format into the Repository layer
    * format output of models to be more friendly for anyone accessing the API
* set up RESTful endpoints a little better (doesn't feel right to use show in dp-contracts endpoint to get data this way, but I was in a rush!)
* create indexes on the MySql tables to optimize data access to those tables
* write front-end to access this API
* write some functional tests (because there's nothing particularly worth unit testing in this bare-bones code)
* create Postman collection for easier access and manual testing (maybe even set up functional tests through it, too)

# Closing comments

Thanks for letting me have the opportunity to show what I can do.  I hope that what I've done impresses enough to help me move forward in the interview process!  Meanwhile, I have a codebase that I can expand on and improve for my own efforts.