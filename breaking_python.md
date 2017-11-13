## Use this branch to share code that you've broke & want others to fix!

#### Right now, how I (kevin) go about doing the 'breaking code' exercises in Zed Shaw's book:
 1. I checkout my 'break_python_kevin' branch
    * `git checkout break_kevin_python`
 2. I grab the files I just committed in my learn_python branch that I want to break
    * `git checkout learn_python_kevin -- ex7.py solutions/ex7.text`
 3. I brake the son-o-bi*8hes 
    * `vim ex7.py` (magical misdoings occur)
 4. I add/commit my broken version of the exercise I checked out : 
    * `git add . & git commit -m "broke dat sh**t, I'll give a $ to whoever can fix it"
 5. I wait to deny all pull requests that come in, cause there's no way anyone can fix this garbage.

#### Stuff You Learn:
 * How to Read \ Understand \ Debug someone elses code:
   * [understanding someone elses code](https://blog.codinghorror.com/when-understanding-means-rewriting/)
   * [reading someone elses code](https://blog.codinghorror.com/learn-to-read-the-source-luke/)
   * [debugging is writing more code](https://blog.codinghorror.com/how-not-to-become-a-rockstar-programmer/)
 * GitHub - [fork-a-repo](https://help.github.com/articles/fork-a-repo/)
 * Git - `git request-pull` [git request-pull doc](https://git-scm.com/docs/git-request-pull) 
 * Git - `git checkout learn_python_<author> -- ex<#_of_exercise>.py solutions/ex<#_of_exercise>.txt` [blogs can help explain](http://nicolasgallagher.com/git-checkout-specific-files-from-another-branch/)