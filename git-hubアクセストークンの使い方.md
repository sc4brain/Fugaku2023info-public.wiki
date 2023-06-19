アクセストークンとは、要するに一時パスワードです。　private repogitoryからDLするときにパスワードを
いろいろな場所から入力するのはセキュリティ上不安があり、一時パスワードを発行することで代行します。<br>
♯ やり方<br>
githubの右上の自分アイコンから[Settings](https://github.com/settings/profile) > [Developer settings](https://github.com/settings/apps) >にまずいきます。<br>
Personal access　tokens > Tokens（classic）を選択してrepo を選択し、トークンを発行します。<br>
git clone時にはusernameとパスワードの代わりにアクセストークンを入力してください<br>