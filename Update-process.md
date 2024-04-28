# Update process

![image](https://github.com/CAMIONPIZZAMANIA/StaticWebSite/assets/5616312/db65ec5c-a1e4-4ae4-a2b4-7bc5b11423c7)

## Task 00 - Prerequisites

* Get new pizza and description (from Customer)

* On Web Storm, switch on develop

```
   git switch develop
```

## Task 01 - Update pizza description and price

File : index.html

## Task 02 - Update pizza visual

File : pizza-du-moment.jpg

## Task 03 - Deliver new content on repo

* Commit new content on develop

```git
    git add .
    git commit -m "feat: update pizza of -month-"
    git push
```

## Task 04 - Update branch main

```git
  git switch develop
  git pull
  git switch main
  git merge develop
  git push
```


## Task 05 - Update S3 and test on S3

## Task 06 - Update Cloud front

## Task 07 - Test as End-user

## Task 08 - Inform customer
