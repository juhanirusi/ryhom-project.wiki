# Database

The project uses PostgreSQL as it's database engine right from the start. The reason to use the same database engine both in development and production instead of relying on SQLite that Django uses by default are as follows:

1. **We can't examine an exact copy of production data locally**, *so when our production database is different from our local development database, we can't grab an exact copy of our production database to examine data locally.*

2. **Different databases have different field types/constraints**, *which means that different databases handle type casting of field data differently. Django's ORM attempts to accommodate those differences, but there's only so much that it can do.*

***

The project consists of 7 main tables that define the structure of how our program stores and gets data from the database. Django also creates some tables to keep track of things, but we're not gonna get into them right here because they aren't relevant. So, let's go through the tables...

## `BaseAbstractModel` & `BaseCommentModel`

Before going into actual tables, let's walk thru a couple of fields we can reuse in our program, and how to reuse them. There's no point in writing some of the model fields to every single of our model's, so let's create a couple of abstract models that we can use in other models so they can inherit the fields of the parent model.

The `abstract` keyword in the base models below mean that Django won't create a database table from these models. These models are just used as models that other models can inherit from.

```python
class BaseAbstractModel(models.Model):
    uuid = models.UUIDField()
    created = models.DateTimeField()
    modified = models.DateTimeField()

    class Meta:
        abstract = True

class BaseCommentModel(models.Model):
    uuid = models.UUIDField()
    author = models.ForeignKey(settings.AUTH_USER_MODEL)
    comment = models.TextField()
    created = models.DateTimeField(auto_now_add=True, editable=False)
    # Comments can have replies as well, so let's use the comment itself as a foreign key
    parent = models.ForeignKey('self', related_name="replies")

    class Meta:
        abstract = True
```

## 1. Account

The `Account` table stores the user accounts and relevant info about the user like their name, email address, profile image and other relevant info.

```python
class Account(AbstractBaseUser, PermissionsMixin):
    uuid = models.UUIDField()
    name = models.CharField()
    username = models.CharField()
    email = models.EmailField()
    gender = models.CharField()
    birthday = models.DateField()
    bio = models.CharField()
    profile_image = models.ImageField()
    website = models.URLField()
    date_joined = models.DateTimeField()
    is_active = models.BooleanField()
    is_staff = models.BooleanField()
    slug = models.SlugField()
```

## 2. Category

The `Category` table will help us categorize the different posts we have in our database. The category table also contains a field called `parent`, which helps us make subcategories that allows to categorize the posts in our database even further.

```python
class Category(models.Model):
    name = models.CharField()
    icon = models.ImageField()
    description = models.TextField()
    slug = models.SlugField()
    parent = models.ForeignKey('self', related_name='sub_categories')
```

## 3. Tags

The `Tag` table will help us "categorize" our posts even further than categories itself can. Tags will be especially helpful in grouping the posts based on similar details that categories are too general for.

```python
class Tag(models.Model):
    name = models.CharField()
    icon = models.ImageField()
    description = models.TextField()
    slug = models.SlugField()
```

## 4. Articles

The `Article` model stores the structure of our articles where the writer can give the article info like a title, summary of the articles contents and a relevant image.

1. The `Article` model takes `BaseAbstractModel` as it's parameter, so we don't need to write the `uuid`, `created` and `modified` fields to the `Article` model.
2. The `author` field holds a reference to the article writer, or in other words, their account.
3. The `content` field is a rich text editor where the user can write the contents of the article.
4. The `categories` field holds a reference to the `Category` model. The field is a `ManyToMany` field because an article can belong to multiple categories.
5. The `tags` field holds a reference to the `Tag` model. The field is a `ManyToMany` field because an article can have multiple tags.

```python
class Article(BaseAbstractModel): # 1
    title = models.CharField()
    summary = models.TextField()
    author = models.ForeignKey(settings.AUTH_USER_MODEL) # 2
    image = models.ImageField()
    image_credit = models.CharField()
    content = RichTextUploadingField() # 3
    categories = models.ManyToManyField(Category) # 4
    tags = models.ManyToManyField(Tag) # 5
    type = models.CharField()
    featured = models.BooleanField()
    status = models.CharField()
    slug = models.SlugField()
```

## 5. ArticleComment

The `ArticleComment` model stores the structure of our comment in the articles.

1. The `ArticleComment` model takes `BaseCommentModel` as it's parameter, so we don't need to write the `uuid`, `author`, `comment`, `created` and `parent` fields to the `ArticleComment` model.
2. The `article` field has a reference to `Article` model, meaning, which article the comment is made into.
3. The `likers` field stores the amount of likes a comment gets, and because a comment can have more than one like, it's a `ManyToMany` field.

```python
class ArticleComment(BaseCommentModel): # 1
    article = models.ForeignKey(Article, on_delete=models.CASCADE) # 2
    likers = models.ManyToManyField(settings.AUTH_USER_MODEL, related_name='article_comments_likes') # 3
```

## 6. Micropost

The `Micropost` model stores the structure of our microposts where the writer can give the micropost info like a title, a image that is the centerpiece of a micropost.

1. The `Micropost` model takes `BaseAbstractModel` as it's parameter, so we don't need to write the `uuid`, `created` and `modified` fields to the model.
2. The `author` field holds a reference to the micropost maker, or in other words, their account.
3. The `tags` field holds a reference to the `Tag` model. The field is a `ManyToMany` field because an article can have multiple tags.
4. The `likers` field stores the amount of likes a comment gets, therefore, it's a `ManyToMany` field.

```python
class Micropost(BaseAbstractModel): # 1
    title = models.CharField()
    author = models.ForeignKey(settings.AUTH_USER_MODEL) # 2
    image = models.ImageField()
    image_credit = models.CharField()
    content = models.TextField()
    tags = models.ManyToManyField(Tag) # 3
    published = models.BooleanField()
    slug = models.SlugField()
    likers = models.ManyToManyField(settings.AUTH_USER_MODEL, related_name='micropost_likes') # 4
```

## 7. MicropostComment

The `MicropostComment` model stores the structure of our comment in the microposts.

1. The `MicropostComment` model takes `BaseCommentModel` as it's parameter, so we don't need to write the `uuid`, `author`, `comment`, `created` and `parent` fields to the `MicropostComment` model.
2. The `post` field has a reference to `Micropost` model, meaning, which micropost the comment is made into.
3. The `likers` field stores the amount of likes a comment gets, and because a comment can have more than one like, it's a `ManyToMany` field.

```python
class MicropostComment(BaseCommentModel): # 1.
    post = models.ForeignKey(Micropost) # 2
    likers = models.ManyToManyField(settings.AUTH_USER_MODEL, related_name='micropost_comment_likes') # 3
```