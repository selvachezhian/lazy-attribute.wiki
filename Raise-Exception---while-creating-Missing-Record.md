Lazy attribute is providing a option to create missing records.  When you are trying to fetch the record, usually it will return the record if it's present otherwise nil.  But in the below case, if the record is not there, it will create the same again in the db.  At the same time, if any validation protect the record being saved in the db it will throw the appropriate exception instead of returning the new record.

```ruby
class User < ActiveRecord::Base

  lazy_attribute :email, create_if_not_found: true, raise_error: true

end
```

```ruby
User['not-present@email.com']

=> #<User id: 2, first_name: nil, last_name: nil, email: "not-present@email.com", password: nil, created_at: "2015-01-19 09:59:26", updated_at: "2015-01-19 09:59:26">
```

At the time of creating the record if any validation block the record being saved in the db, it will throw the appropriate exception instead of returning the new record.

```ruby
user = User['invalid email']

=> ActiveRecord::RecordInvalid: Validation failed: Email Please enter valid email format
```