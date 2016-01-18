# Best Practices

After using this in production for a few months at Onfido, we've built up a few conventions for building Tzu and [Tradesman](https://github.com/onfido/tradesman) commands that work well with our code.

## Request Objects

### Do: use request objects to map hash input

Using request objects makes your code cleaner and makes it easy to encapsulate validation rules.  At Onfido, we use `virtus` and `ActiveModel::Validations` for these objects; but Tzu only checks if the request object responds to `valid?`

```ruby
class DoSomething
   include Tzu

   def run(params)
      puts "#{params[:id]}#{params[:attributes]}"
   end
end

class Request
  include Virtus.model
  include ActiveModel::Validations

  validate :id, :attributes, presence: true

  attribute :id, Integer
  attribute :attributes, Hash
end

class DoSomethingWithRequest
   include Tzu

   request_object Request

   def run(params)
      puts "#{params.id}#{params.attributes}"
   end
end
```

On the calling side, this means we don't need to explicitly map hashes, which is a little clunky:

```ruby
# hmmm
class SomeController
   def update
      DoSomethingWithRequest.run(Request.new(params))
   end
end

# cleaner
class SomeController
   def update
      DoSomethingWithRequest.run(params)
   end
end
```

### Do: consider using polymorphic input

Sometimes we've encountered scenarios where a command object does need more polymorphic input.  In this case, we recommend checking expectations against a consistent interface e.g. `input.respond_to?(:attributes)`, rather than using a static request object.

## Result Handling

### Do: use block handling on the top-level only

We've found success/failure blocks elegant at architectural boundaries e.g. when returning a result in a Rails controller:

```ruby
class SomeController
  def create
    DoSomething.run(params) do
      success do |result|
        render status: 201
      end
      invalid do |e|
        raise ApiError::ValidationError.new(e)
      end
    end
  end
end
```

They are overkill & obscure normal sequential behaviour when used in nested commands:

```ruby
class DoSomething
  include Tzu

  def run(params)
    ChildCommand.run(params) do
      success do |result|
        AnotherCommand.run(params) do
          success do |result|
             # ad nauseam
          end
      end
      invalid do |e|
        raise ApiError::ValidationError.new(e)
      end
    end
  end
end

# much better
class DoSomething
  include Tzu

  def run(params)
    ChildCommand.run(params)
    AnotherCommand.run(params)
  end
end
```

### Don't: use validation for exception-control flow

Uncaught exceptions bubble up to common handlers in Rails or Sinatra.  Catching these as `invalid` means (a) they don't show up in our logic and (b) isn't semantically correct, as a validation error is a "soft" failure.

```ruby
# please don't do this
class DoStuff
  include Tzu

  def run
    do_all_the_things
  rescue => e
    invalid!(e)
  end
end
```

As it turns out, we don't use explicit calls to `fail` very often, _except_ for validation.  [Need more monads](http://fsharpforfunandprofit.com/rop/), probably.

## Nesting

### Do: fail fast for nested commands

If you're not going to specifically handle a failed state, then it's usually better to fail fast for a nested command, rather than explicitly checking for error:

```ruby
# blergh
class DoSomething
  include Tzu

  def run(params)
    if ChildCommand.run(params).success?
      AnotherCommand.run(params)
    end
  end
end

# huzzah
class DoSomething
  include Tzu

  def run(params)
    ChildCommand.run!(params)
    AnotherCommand.run!(params)
  end
end
```