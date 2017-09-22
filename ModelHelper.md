The `ModelHelper` class is used for creating eloquent models, whether it's with or without the [Validatable](#) trait.

### Example usage

```php
class CustomerController extends Controller
{
    protected $model;

    public function __construct(ModelHelper $helper)
    {
        $this->model = $helper;
    }

    public function show(Customer $customer)
    {
        return $customer;
    }

    public function store(Request $request)
    {
        return response()->json($this->model->create(Customer::class, $request->all()), 201);
    }

    public function update(Request $request, Customer $customer)
    {
        return $this->model->fill($customer, $request->all(), $save = true);
    }

    public function destroy(Customer $customer)
    {
        $customer->delete();
        return response(null, 204);
    }
}
```