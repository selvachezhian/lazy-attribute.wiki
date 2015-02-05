Basic usage of the lazy_attribute gem

```ruby
class User < ActiveRecord::Base

  lazy_attribute :email

end
```

then you can use anywhere in your application like below, this will return the user object if the value is matched

```ruby
User['sample@email.com']

=> #<User id: 1, first_name: "Admin", last_name: "User", email: "sample@email.com", password: "21232f297a57a5a743894a0e4a801fc3", created_at: "2015-01-19 09:59:26", updated_at: "2015-01-19 09:59:26">
```

If the value is not matched, then `nil` will be returned instead of the User object

```ruby
User['not-present@email.com']

=> nil
```