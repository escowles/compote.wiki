# heroku cheatsheet
get a vanilla rails app running in heroku

1. make sure your app has a Procfile and uses postgres in production

  * https://github.com/escowles/compote/blob/main/Procfile
  * https://github.com/escowles/compote/blob/main/config/database.yml#L25-L30

2. make sure your app has ruby and linux platforms
  ```
  $ bundle lock --add-platform x86_64-linux --add-platform ruby
  ```

3. install heroku
  ```
  $ brew tap heroku/brew && brew install heroku
  ```

4. login to heroku
  ```
  $ heroku login
  ```

5. create a heroku app
  ```
  $ heroku create
  ```

6. push your main branch to heroku to deploy (or push a local branch to heroku's
   main branch)
  ```
  $ git push heroku main
  $ git push heroku my-branch:main
  ```

7. heroku doesn't automatically do everything on the remote like capistrano does,
   so you need to manually migrate your database:
  ```
  $ heroku run rake db:migrate
  ```

8. you can look at the logs if there are problems
  ```
  $ heroku logs -n 200
  $ heroku logs --tail
  ```

9. you can also open a console if you need to debug
  ```
  $ heroku run rails console
  ```