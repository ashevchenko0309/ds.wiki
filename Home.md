merge

```bash 
cd <папка первого репозитория>
git remote add second_repo <URL второго репозитория>
git fetch second_repo
git merge --no-ff --allow-unrelated-histories -m "initialized uiKit" second_repo/main

```