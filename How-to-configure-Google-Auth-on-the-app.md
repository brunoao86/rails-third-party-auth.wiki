Hi! On this page you will learn how to setup your **Google API** account to authenticate with Google and get your API keys.

First of all, open: <https://console.developers.google.com/>

And follow the prints with the arrows and highlights below, it's pretty self-explanatory:

# Step 01
![Step 01](http://res.cloudinary.com/dbgv8nukd/image/upload/v1507472306/rails-third-party-auth/step_01_j1k7vo.png)

# Step 02
![Step 02](http://res.cloudinary.com/dbgv8nukd/image/upload/v1507472306/rails-third-party-auth/step_02_w8sf8p.png)

# Step 03
![Step 03](http://res.cloudinary.com/dbgv8nukd/image/upload/v1507472305/rails-third-party-auth/step_03_five5u.png)

# Step 04
![Step 04](http://res.cloudinary.com/dbgv8nukd/image/upload/v1507472307/rails-third-party-auth/step_04_fx6o9r.png)

# Step 05
![Step 05](http://res.cloudinary.com/dbgv8nukd/image/upload/v1507472306/rails-third-party-auth/step_05_jpvzrv.png)

# Step 06
![Step 06](http://res.cloudinary.com/dbgv8nukd/image/upload/v1507472306/rails-third-party-auth/step_06_yyfp3h.png)

# Step 07
![Step 07](http://res.cloudinary.com/dbgv8nukd/image/upload/v1507472306/rails-third-party-auth/step_07_mxppmr.png)

# Step 08
![Step 08](http://res.cloudinary.com/dbgv8nukd/image/upload/v1507472307/rails-third-party-auth/step_08_njio8y.png)

# Step 09

This is one of the most important part. Pay attention to the **Number 3** of this step, because the *URI* must match with [a route](https://github.com/brunoao86/rails-third-party-auth/blob/master/config/routes.rb#L2) from `config/routes.rb`.

To test this project locally, you must put exactly this: <http://localhost:3000/auth/google_oauth2/callback>

The other *URI* you can ignore for now, since you are not running your project elsewhere.

![Step 09](http://res.cloudinary.com/dbgv8nukd/image/upload/v1507472307/rails-third-party-auth/step_09_i0kasq.png)

# Step 10

Now you have your keys! :tada:

Copy the keys because we will need it on the last step! 😎 

![Step 10](http://res.cloudinary.com/dbgv8nukd/image/upload/v1507472307/rails-third-party-auth/step_10_ue12gd.png)

# Step 11
![Step 11](http://res.cloudinary.com/dbgv8nukd/image/upload/v1507472307/rails-third-party-auth/step_11_cefyzp.png)

# Step 12
![Step 12](http://res.cloudinary.com/dbgv8nukd/image/upload/v1507472307/rails-third-party-auth/step_12_kijlbq.png)

# Step 13
![Step 13](http://res.cloudinary.com/dbgv8nukd/image/upload/v1507472307/rails-third-party-auth/step_13_ni5bbw.png)

# Step 14
![Step 14](http://res.cloudinary.com/dbgv8nukd/image/upload/v1507472308/rails-third-party-auth/step_14_f6et8d.png)

# Step 15

Finally, open the file `config/local_env.yml` and put your keys (**Client ID** and **Client Secret**) [in the right place](https://github.com/brunoao86/rails-third-party-auth/blob/master/config/local_env.yml#L2-L3), on **development** environment.

*Note:* If your project is already running. Please, stop it and run it again to load the keys! :v:

# Reference

[Rich on Rails - Google Authentication in Ruby On Rails](https://richonrails.com/articles/google-authentication-in-ruby-on-rails/)