Spoke to Ed this morning to try to work out the problem we were having with Travis and 'has_secure_password'. Even with the help of the coach, we were unable to solve this and he suggested that we instead don't use it as it is blocking our progress at the moment. 

Despite frustrations, we all learned a lot from this process - going forward we need to focus on *continuous* integration. 

We decided to go back to the last successful merge and build up from there in small steps, merging each feature at a time to reduce the chance of a conflict. As we had already done the logic previously, it didn't take too long for us to get back to the stage where users could sign up and login. The only difference is that we now don't have an encrypted password but this is something we will revisit later. 

Gui and Stu working on merge conflicts in relation to simplecov. 

The next things to look at are:

* Simplecov conflicts 
* Links between pages (at the moment users have to visit /login /signup (for example) manually to get to those pages 
* Merge in the posts branch 