## Welcome to the venga-bugs wiki!

---

### Ribeiro

#### TODO list:
- Finish user slug
- Test Referral API

#### Before Production:

```
apidoc -f ".*\\.rb$" -i api/ -o public/
apidoc-swagger -i api/ -o doc/

git add --all
git commit -am ""
git push origin master
git push heroku master
```

---

## Before Release

- Stripe Production setup