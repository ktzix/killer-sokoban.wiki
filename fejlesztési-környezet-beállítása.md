# fejlesztési környezet beállítása
## git telepítése 
https://git-scm.com/
githubra regisztrálni
## maven telepítése
https://maven.apache.org/install.html
## git eye
telepítsük a git eye klienst. 
![](https://github.com/ktzix/killer-sokoban/blob/master/doc/gitEye1.PNG)
step 2
![](https://github.com/ktzix/killer-sokoban/blob/master/doc/gitEye2.PNG)
clone URI
![](https://github.com/ktzix/killer-sokoban/blob/master/doc/gitEye3.PNG)
URI : https://github.com/ktzix/killer-sokoban.git
username : felhasználónév
password : jelszó
next
![](https://github.com/ktzix/killer-sokoban/blob/master/doc/gitEye4.PNG)
directory kiválasztása
finish

https://www.collab.net/downloads/giteye
## eclipse beállítás
(intelijIDEA ban sokkal egyszerűbb minden, de ki mit szeret)

help -> eclipse marketplace -> eGit git integration for eclipse plugin telepítése

help -> eclipse marketplace -> m2e maven plugin telepítése
### maven projekt hozzáadása
file -> import -> existing maven project -> next
root directory: a gitEye kliensben megadott könyvtárat válasszuk ki
pom.xml kiválasztása -> finish
## git
aktuális állapot a könyvtárban
```bash
git status
```
változások hozzáadása staging area hoz (staging areaban található fájlok kerülnek bele a következő commitba)
```bash
git add --all 
```
változások commitálása
```bash
git commit -m"sajat commit üzenetem" 
```
változások feltöltése távoli repositoryra(FIGYELEM! git push előtt mindig git pull!!!!!!!!!!!!!!!!!!!!!!)
```bash
git push 
```
távoli szerverről letölti a változásokat
```bash
git pull
```