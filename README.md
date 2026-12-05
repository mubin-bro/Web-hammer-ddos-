
pkg install gh -y
gh auth login

gh repo create web-hammer --public
cd web-hammer
git init
git add .
git commit -m "WEB HAMMER v8.0 - DEV BY MUBIN BRO"
git push origin main
