Lazy attribute is providing a option to raise record not found exception for missing records.  When you are trying to fetch the record, usually it will return the record if it's present otherwise nil.  But in the below case, if the record is not there, it will raise `ActiveRecord::RecordNotFound` exception instead of returning `nil`.

```ruby
class User < ActiveRecord::Base

  lazy_attribute :email, raise_error: true

end
```

```ruby
User['not-present@email.com']

=> ActiveRecord::RecordNotFound: ActiveRecord::RecordNotFound
```