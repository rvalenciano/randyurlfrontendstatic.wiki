Welcome to the **randyurl** wiki!


This site is meant to get shorter urls from big ones. 

The backend is alive in [here](https://mysterious-brook-25123.herokuapp.com/y/z)
The front end is alive in [here](https://hydrographer-card-14108.netlify.com/).

I will add some photos of the system.

# Backend

The backend is ruby 2.3.3, rails 5.1.4. Unit tests are implemented with rspec, factory girl and faker for data. We missed integration tests because of time. Simplecov used for coverage.

It consists mainly of an API, versioned, that you can find the following paths:

* GET `v1/urls`
* GET `v1/top`
* POST `v1/urls` This endpoint retrieves the short url from a big one.
* POST `v1/bot`  This deletes all urls in the database and seeds new real ones grabbed randomly from Wikipedia. We use a web crawler for it.

As mentioned in the readme, Redis is used as model cache. Suckerpunch for async update of access if Redis has the short url. Rails admin for CRUD management, available in `/admin` url. We added active model serializers, it's use was minimal though.

Some images of the backend:

### The admin:

![admin](https://user-images.githubusercontent.com/5366444/30236099-e6f7de18-94cf-11e7-9796-99413e71fddc.png)

### Url Endpoints

Initially:

![url endpoint](https://user-images.githubusercontent.com/5366444/30236028-ad4f567e-94ce-11e7-8ef7-2e741aad3e44.png)

After 4 access, being served by redis and access updated async with suckerpunch :

![endpoint](https://user-images.githubusercontent.com/5366444/30236029-ad568322-94ce-11e7-9ac4-a276805cb665.png)

### Rubycritic

To check code quality:


![Rubycritic overall result](https://user-images.githubusercontent.com/5366444/30236037-ad72eea4-94ce-11e7-852b-195308861079.png)


Code Smells

![Code Smells](https://user-images.githubusercontent.com/5366444/30236027-ad393a38-94ce-11e7-84ca-fd3ff3583f7e.png)


The whole report can be generated running `rubycritic` in the root of the project.

### Brakeman report:

![brakeman](https://user-images.githubusercontent.com/5366444/30236123-4237a038-94d0-11e7-81d2-1e7c5b891f0d.png)


### Coverage

Using simplecov, it's 50 %, because of time was not able to raise it higher.

![](https://user-images.githubusercontent.com/5366444/30236150-86349a48-94d0-11e7-8b50-c0bb7bb77ec2.png)
***


# Frontend

The frontend was built with Angular 4, angular-cli and ngx-bootstrap. The page is hosted with Netilify since are just static files.

The page is divided in three sections, _bot_, _top 100_, and _get my short url_

## Bot

Going to the bot section (3rd tab)

![Before talking with bot](https://user-images.githubusercontent.com/5366444/30236030-ad57185a-94ce-11e7-80f0-9c367511210a.png)

Bot working

![bot working](https://user-images.githubusercontent.com/5366444/30236032-ad586ca0-94ce-11e7-958b-4270d71baeec.png)

Bot's response

![response](https://user-images.githubusercontent.com/5366444/30236031-ad57464a-94ce-11e7-8642-58940a40e3f5.png)

## Short Urls

Going to the 2nd tab, we have shorten urls. We are gonna use this long URL:


![long url](https://user-images.githubusercontent.com/5366444/30236033-ad5ad4c2-94ce-11e7-8ad8-51c8376d09f4.png)


Before getting the nice url

![](https://user-images.githubusercontent.com/5366444/30236034-ad652cce-94ce-11e7-9ddc-e8d3c7efb414.png)


Getting the nice and short url:

![somewhat](https://user-images.githubusercontent.com/5366444/30236036-ad721e66-94ce-11e7-81d8-d69803f7dab1.png)

Validating that the short url actually maps to the long one:

![](https://user-images.githubusercontent.com/5366444/30236035-ad721d08-94ce-11e7-88de-cf20675b58ba.png)

It does:

![works](https://user-images.githubusercontent.com/5366444/30236038-ad7370ea-94ce-11e7-9711-7a7fd63999ee.png)


## Top 100

Its just a table with top 100 ORD ASC, and added a refresh button.

![table](https://user-images.githubusercontent.com/5366444/30236039-ad75046e-94ce-11e7-8d62-afb7c551bbd9.png)

