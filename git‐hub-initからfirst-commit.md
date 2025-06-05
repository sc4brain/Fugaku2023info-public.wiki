- or create a new repository on the command line  
echo "# tmp" >> README.md  
git init  
git add README.md  
git commit -m "first commit"  
git branch -M main  
git remote add origin https://github.com/TKazawa/tmp.git  
git push -u origin main  
- or push an existing repository from the command line  
git remote add origin https://github.com/TKazawa/tmp.git  
git branch -M main (?)  
git push -u origin master (sc4brainではこっちがいまは正しい。　個人レポなら   git push -u origin main)  
- githubで変更後　 
git pull (ローカルで実行　githubと同期される)