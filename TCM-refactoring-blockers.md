# TCM refactoring

The wider SROC team is keen to get an understanding of what effort would be involved in refactoring the Tactical Charging Module to use the CMA instead of doing stuff itself.

In essence, we want the TCM to become just a UI with the actual logic for managing charges and producing the files for SOP handled by the CMA.

However, we have blockers both to doing the work and for giving any kind of accurate assessment of what is involved.

## Lack of knowledge

Those of us being asked to make the assessment have the least time and experience in the domain of SROC. We are also very new to these codebases. To get a sense

- Charging Module is 6.5K lines of code
- Tactical Charging Module is 17K lines of code

## TCM Ruby version

> Not a direct blocker, but something that should be resolved before refactoring the TCM.

The current ruby version is very out of date and no longer supported or maintained. Currently, it's 2.4.1 (March 2017). The latest is 2.7.1 (March 2020).

This needs to be updated unless the service will be made redundant as part of the refactoring.

## TCM Rails version

> Not a direct blocker, but something that should be resolved before refactoring the TCM.

The current rails version is very out of date and no longer supported or maintained. Currently, it's 5.1.1 (May 2017). The latest v5 version is 5.2.4.3 (May 2020). Rails v5.2 is still receiving security fixes at least. But the project would still need to be updated to it.

The latest version of Rails is 6.0.3.2 (June 2020)] Only Rails v6.0 is getting bug fixes as well as security updates. If the service will not be made redundant as part of the refactoring it needs to be updated.

## TCM PostgreSQL version

> Not a direct blocker, but something that should be resolved before refactoring the TCM.

The version used is PostgreSQL 9.5.19. The current latest stable version of PostgreSQL is 12.4 though version 13 is due to be released Sep 24 2020!

Version 9.5 is the lowest version of PG that AWS RDS supports. We can expect in the near future notice from AWS of the need to update (this has happened on over services I have worked on and the time given was only a month or so!)

## TCM Test coverage

The TCM is blighted by a very low level of unit testing, and an automated acceptance test no one has a real understanding of or what it is covering.

So as we make changes to the code there is a high risk we will break things. It's not so much these get through to production, more that these breaks will stall development. How often this happens is an unknown we can't factor for but will impact the time it takes to deliver.

## TCM interface design

> This one can be overcome but only through allowing the developers time for investigation

All activity related to data in the TCM is based on queries directly to its own database. The framework it uses (Rails) is designed to tightly couple how data is held in a table with how it's represented in code (the model). It then uses the model to build the UI (views) users see.

We need time to understand how, for example, a customer file for each regime is stored, viewed, and interacted with in the TCM to understand what is needed to switch the underlying functionality to use the CMA API instead.

## CMA only supports WRLS

The CMA currently only has support for WRLS. It does not have support for the other regimes.

The following tries to explain the situation. A GET request to `/v1/wrls/billruns` will return the bill runs for that regime. The `/wrls/` in that url is actually dynamic. It can be anyone of `[cfd, pas, wml, wrls]` and this is what the endpoint code uses to know what logic to run to return the right bill runs.

Currently, this is held in the following structure

- app
  - schema
    - pre_sroc
      - wrls
        - `approval_request.js`
        - `attribute_map.js`
        - `bill_run.js`
        - `bill_run_create_request.js`
        - [... 17 other files specific to WRLS]
    - sroc
      - [empty]

There are no folders of code for the `cfd`, `pas`, and `wml` regimes. If the regime was something other than `wrls` the endpoint would have no logic to call. So before we can refactor a regime in the TCM to use the CMA, we need to add support for that regime to the CMA. The first step would be picking one. But we then have additional blockers

### No details of the differences

The current developers who would be implementing the support for the selected regime will have the least knowledge of what differences there are between it and WRLS. So they would need additional support as they implement each 'feature' (billrun, customer file, transaction etc) to understand what changes if any are needed.

### Lack of extensibility of the schema

Some things in the WRLS schema are likely to be the same in the selected regime. However, where they are we will **not** simply copy and paste. We cannot as we have a responsibility to produce quality, maintainable code. We also know that more regimes are to follow.

So where there is reuse the existing code would need to be refactored to allow this. This will impact the existing WRLS code and add an initial overhead. A positive is the additional regimes will benefit from the work so their implementations will be much quicker.

## Location of data

We still don't have a clear grasp of the data needs, specifically where data needs to reside. Both the TCM and the CMA are separate systems currently designed to run independently. Once the TCM starts being refactored to use the CMA we need to understand where its data should sit.

Some things will always reside in the TMA such as user accounts. What we currently don't understand is how much of the billing and customer data

- needs to continue to be stored in the TCM
- needs to be stored solely in the CMA
- needs to be synced between the 2

## Update environment config

In order to start testing and confirming what we refactor, we'll need to update the AWS environments so that the TCM can speak to the CMA.
