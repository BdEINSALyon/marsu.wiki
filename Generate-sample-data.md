### Connect with bash
```
heroku run bash
```

### Open rails console
```
rails console
```

### Start generating data 😄 
```ruby
3.times do
  begin
    FactoryGirl.create :membership
    rescue => _
  end
end
```
```ruby
3500.times do
  begin
    FactoryGirl.create :student, :is_member, :with_department, :with_study_year
    rescue => _
  end
end
```
