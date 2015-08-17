Our release cadence tries for every 8 weeks on Fridays. The branch for a particular release is cut on the Monday 11 days prior to that and then rigorously tested. It might be delayed if there are any issues found during testing. Point releases will be done as needed for major bugs.

# Dates

* 3.9.0 -- August 14th 2015 (cut on August 3rd 2015)
* 3.10.0 -- October 9th 2015 (cut on September 28th 2015)
* 3.11.0 -- December 4th 2015 (cut on November 23rd 2015)
* 3.12.0 -- January 29th 2016 (cut on January 18 2016)

# Previous Releases

Version | Cut Date | Expected Release Date | Actual Release Date
------------|--------------|---------------|------------
3.9.0 | August 3rd 2015 | August 14th 2015 | -
[3.8.0](http://hhvm.com/blog/9803/hhvm-3-8-0) | June 22 2015 (originally June 8th) | July 6th 2015 (originally June 19th) | July 13th 2015
[3.7.0](http://hhvm.com/blog/9059/hhvm-3-7-0) | April 13th 2015 | April 24th 2015 | April 27th 2015
[3.6.0](http://hhvm.com/blog/8849/hhvm-3-6-0) | February 16th 2015 | February 27th 2015 | March 11th 2015
[3.5.0](http://hhvm.com/blog/7637/hhvm-3-5-0) | - | - | January 16th 2015
[3.4.0](http://hhvm.com/blog/6899/hhvm-3-4-0) | - | - | November 14th 2014
[3.3.0](http://hhvm.com/blog/6239/hhvm-3-3-0) | September 1st 2014 | September 12th 2014 | September 19th 2014
[3.2.0](http://hhvm.com/blog/5609/hhvm-3-2-0) | July 7th 2014 | July 17th 2014 | July 17th 2014
[3.1.0](http://hhvm.com/blog/5195/hhvm-3-1-0) | May 12th 2014 | May 22nd 2014 | May 29th 2014
[3.0.0](http://hhvm.com/blog/4349/hhvm-3-0-0) | March 17th 2014 | March 27th 2014 | March 27th 2014
[2.4.0](http://hhvm.com/blog/3287/hhvm-2-4-0) | January 20th 2014 | January 30th 2014 | February 1st 2014
[2.3.0](http://hhvm.com/blog/2393/hhvm-2-3-0-and-travis-ci) | - | - | December 13th 2013
[2.2.0](http://hhvm.com/blog/1301/hhvm-2-2-0) | - | - | October 17th 2013 

## Why?

At Facebook, HHVM is pushed every 2 weeks (as you can see from the [NEWS](https://github.com/facebook/hhvm/blob/master/NEWS) file), but having everyone in the world update every 2 weeks would lead to too much testing and churn. After asking around this seems to be a good compromise between churn and getting new features. In the future we could switch to every 6 weeks or 10 weeks or any multiple of 2 that the community likes.

## Can I have it faster?

Sure, you can run `hhvm-nightly` from the same repo. That is rebuilt every night from master.

## What about long-term support?

See [our page on LTS releases](https://github.com/facebook/hhvm/wiki/Long-term-support-%28LTS%29).