# :sparkles: How To Use TESTNOW Effectively :sparkles:
Before we get to some tips and tricks on how to make our Automation code TestNow compatible, lets just quickly run through the background.

## :arrow_right: PREFACE :arrow_left:
Here in this short story there are going to be some tips and tricks which will help enable the usage of TestNow to the fullest. Like every other software, TestNow also has some best practices, some environment variable which when consumed and used effectively, can increase efficiency of overall Automation. Followin are the few things in brief which we are going to be covered below:  
* What is TestNow?  
* How to make your code connect to TestNow browsers  
* TestUrl Flexibility
* Parallel execution 

## :arrow_right: WHAT IS TESTNOW? :arrow_left:  
**TestNow** is an extremely powerful tool which helps you to _execute_ your Selenium Automation suite. Now when I say _execute_, it means one can use its existing Automation suite to do the following:

1. Run it on any number of browsers of any versions, all in parallel
2. Use it to do Load testing by putting real time load from 100's of parallel browsers
3. Execute manual test cases on any browser using TestNow's manual testing feature

As a bonus you also get an option to do manual testing on any browser-version combination and also do a url check of your application, again on any browser-version combination.

Now that was a small brief gist on what is **TESTNOW**.


## :arrow_right: BROWSER COMPATIBILITY :arrow_left:
From the above gist, we know that **TestNow** does all its magic using browsers so we must make sure that our automation code is apt enough to initiate and configure all possible browsers supported by Selenium correctly.

### 1. How to Connect your code to TestNow browsers?? :eyes: :eyes:   
TestNow exposes an environment variable called **_BROWSER_**. This variable contains value as the browser name. Following are the possible values:  
```
BROWSER=firefox  
BROWSER=chrome  
BROWSER=opera  
BROWSER=ie  
BROWSER=safari  
BROWSER=android  
BROWSER=androidchrome
```

So to configure the browsers correctly, one needs to consume this environment variable in the automation code and use a switch/case statement or simply if-else to jump to right browser initialization.

For example:
```
browser = ENV['BROWSER'].downcase
case browser
  when 'chrome'
    launch_driver_chrome
  when 'firefox'
    launch_driver_firefox
end
```
To see full code for interacting with BROWSER variable, please click [here](https://github.com/opexsw/testnowrubyexample/blob/master/features/support/hooks.rb).

### 2. How to instantiate and configure webdrivers correctly :eyes: :eyes:  
WebDriver Configurations does not directly imapact any feature of TestNow but if webdrivers are not configured correctly, your tests might fail and you will not be able to use the power of TestNow to the fullest.  
Every browser have something unique about the way it is initiated and configured, all these information is present in innumerable documents about selenium found on the internet. So just to summarize, you can find few ideal and tested ways of all browser initialization and configuration for all selenium supported browsers  [here](https://github.com/opexsw/testnowrubyexample/blob/master/features/support/driver_config.rb).


## :arrow_right: APPLICATION UNDER TEST - URL FLEXIBILITY :arrow_left:  
An application under test has a url using which we test the application. Now url is something which can change with time, environment, deployment and many other factor. When url changes, changes have to be made in the code as well.  
  
Here TestNow comes into picture which helps the code to become url independent by giving an option to enter url from the TestNow UI. Please see the image below:  
![TestNow Image](https://github.com/opexsw/testnowrubyexample/blob/master/data/TestNow_Screenshot1.png)

From the above image we can see that there is an option to enter **_Application URL_** in the TestNow UI, once the job starts this is exposed in an environment variable called **_TEST_URL_** as follows:  
``` TEST_URL=http://yourdomain ```
  
So to make our automation code url independent, we just need to consume this environment variable in out webdriver code, something like following:  
Example
```
url=ENV['TEST_URL']
driver.get(url) or driver.navigate.to(url)
```  
This helps running automation suite on any environment irrespective of changing anything in your main code.   

## :arrow_right: USING UNIQUE DATA FOR EACH EXECUTION :arrow_left:
Now there might be requirement to use unique data for each execution. Few example requirements are as follows:  
1. Use different login credential set for each execution when running 10 browsers in parallel  
2. Buy unique product for every execution on e-commerce website  
3. Select a different dropdown value for each execution  

Seems a little different right, well we at TestNow have a solution for you. TestNow exposes an environment variable called **_RUN_INDEX_** which has a unique incremental value for each browser. For example if you are executing your tests on 5 parallel browsers, RUN_INDEX will be incrementing from **0** to **4** respectively for each browser. 
```
RUN_INDEX=0     # Browser 1
RUN_INDEX=1     # Browser 2
RUN_INDEX=2     # Browser 3
...
...
...
RUN_INDEX=n-1   # Browser n
```

Lets see if we can get a solution to the above mentioned 3 example problems using **RUN_INDEX** varaible.  
1. We can maintain a csv of different users/password pairs and use **RUN_INDEX** value to fetch unique rows of credentials pair for each instance of browser.  
2. We can use value of **RUN_INDEX** variable and use it as our locator index to buy different product in every instance of the browser.  
3. Similar to 2 we can use the value of ** RUN_INDEX** variable and pass it to Select Dropdown method which will in turn select based on dropdown index.

## :arrow_right: REPORTING :arrow_left:
TestNow displays 2 types of reports to users, when I say display, it means, TestNow does create any report of its own, it only displays the reports which are created by the users automation suite. To use the reporting feature of TestNow, it is mandatory that the automation suite has a valid reporting framework and it creates reports in both **__html__** and **__json__** formats.   
A user has to enter the relative path to its home directory and json format file name while triggering a TestNow job. See image below:  
![TestNow Image](https://github.com/opexsw/testnowrubyexample/blob/master/data/TestNow_Screenshot2.png)  


There are 2 types of reports displayed via TestNow. Following are 2 types of reports:  
### 1. Individual html reports for each browser instance :eyes: :eyes: 
This is an html report where you can see what is the result of the automation suite in a particular browser. For example if we execute our suite in 3 browsers, then individual reports shows result for browser respective execution. To view Individual report, we need to click on the browser bubble on our job specific dashboard. Please see the image below:   
 
![TestNow Image](https://github.com/opexsw/testnowrubyexample/blob/master/data/TestNow_Screenshot3.png)  

### 2. Consolidated report as a summary for all browser instances :eyes: :eyes:
Now if one wants to see a summary or a consolidated report of what happened across all browsers, then even for that TestNow has a solution. By clicking the consolidated reports link (refer above image), we can view a summary of the result across all browsers. Please view below image of consolidated report:    

![TestNow Image](https://github.com/opexsw/testnowrubyexample/blob/master/data/TestNow_Screenshot4.png)


## :arrow_right: SUMMARY :arrow_left:
So from the above story we have learned that TestNow is a powerful tool to execute a set of any Selenium Automation suite on any browser/version permutation. We also saw that TestNow exposes few environment variables as follows:
```
BROWSER -- Helps you chose which browser to initialize by simple using switch-case inside the code.
TEST_URL -- Gives you url flexibility so hardcoded url can be removed from inside of the code
RUN_INDEX -- Gives you the power of uniqueness of every instance of browser
```
Also TestNow shows 2 types of reports, individual for each browser instance and consolidated for all browser instances.  
If one uses these above tips and tricks into their Automation suite, TestNow will not only be powerful and useful to them but it will be awesome.  

## :arrow_right: AUTHOR :arrow_left:  
* Name: __Kaushal Rupani__ :sunglasses:
* Organization: __[Opex Software](http://opexsoftware.com)__ :star:
* Email: __[kaushal.rupani@opexsoftware.com](mailto:kaushal.rupani@opexsoftware.com)__