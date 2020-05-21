# 1. Tutorial

This tutorial introduces **`django_pds`** by means of example. We will walk through how to create CRUD rest API for your website and by the term **`REST API`** we are actually referring a generic REST API, by which you can do all the CRUD operations without creating multiple endpoints for multiple MongoDB collections.

We will be creating a simple CRUD REST API with `django_pds`

## 1.1 Getting started

Before we start, make sure you have installed a MongoDB instance on your machine and running.

If you haven't installed `django_pds`, install it

```python
pip install django_pds
```

## 1.2 Defining our documents

`django_pds` has two pre-defined documents, `SimpleBaseDocument` and `BaseDocument`. In the later sections, we will be discussing how to use both of them.

As `django_pds` is built on top of `Django` and `MongoEngine`, we hope that you read their documentation as well.

## 1.2 Insert Rest API

