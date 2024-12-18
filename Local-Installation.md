# Local Installation
This repository is updated frequently, sometimes a few times a day.   
We suggest users reinstall everytime before using it, so that you always have the most recent version.   
       
### 1. Update R and RStudio to the most recent version.
### 2. Install the RTutor package
Run this code in RStudio:
``` r
# Install 'remotes' package
if (!require("remotes")) {
  install.packages("remotes")
}
library(remotes)

# Install 'heyshiny' package, for voice input
install_github("jcrodriguez1989/heyshiny", dependencies = TRUE)
# Install 'RTutor' package
install_github("gexijin/RTutor")
```

### 3. Install other R packages when prompted.
If you want to use additional R package for analyzing your data, you should install these in your computer too.   
   
### 4. Obtain an API key from OpenAI
> 1. Create a personal account at [OpenAI](https://openai.com/api/).
> 2. After logging in, click on Personal from top left.
> 3. Click Manage Account and then Billing, where you can add Payment methods and set Usage limits. $3-$5 per month is more than enough for most people.
> 4. Click on API keys to create a new key, which can be copied.

### 5. Use the API key with RTutor
There are several ways to do this:   
   
> * After the app is started, you can click on Settings and paste the API key.
> * You can also save this key as a text file called "api_key.txt" in the working directory.
> * Or, you can create an environment variable called "OPEN_API_KEY" where the value is your API key. Here are the instructions for [Windows](https://docs.oracle.com/en/database/oracle/machine-learning/oml4r/1.5.1/oread/creating-and-modifying-environment-variables-on-windows.html), [Mac](https://phoenixnap.com/kb/set-environment-variable-mac), and [Linux](https://linuxize.com/post/how-to-set-and-list-environment-variables-in-linux/).   
   
### 6. To start RTutor
Run this code in RStudio:
``` r
library(RTutor)
run_app()
```
