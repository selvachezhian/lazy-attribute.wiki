Lazy attribute is providing a option to create missing records.  When you are trying to fetch the record, usually it will return the record if it's present otherwise nil.  But in the below case, if the record is not there, it will create the same again in the db.

```ruby
class User < ActiveRecord::Base

  lazy_attribute :email, create_if_not_found: true

end
```

```ruby
User['not-present@email.com']

=> #<User id: 2, first_name: nil, last_name: nil, email: "not-present@email.com", password: nil, created_at: "2015-01-19 09:59:26", updated_at: "2015-01-19 09:59:26">
```

At the time of creating the record if any validation block the record being saved in the db, then the new object will be returned.  We can see the error by `errors` method.

```ruby
user = User['invalid email']

user.errors.message
=> {:email=>["Please enter valid email format"]}
```