Welcome to the coffee-shop-demo wiki!

## Database definition

### User Schema
```
{
    zaloId: String, // ID để định danh user trên hệ thống Zalo theo ứng dụng của bạn.
    followerId: String, // ID user theo Official Account, bạn có thể sử dụng ID này để gửi tin nhắn cho user.
    birthday: Date,
    name: String,
    gender: String,
    picture: String,
    status: { type: Number, default: 0 },
    isFollowing: Boolean,
}
```

### Product Schema
```
{
    sku: { type: String, unique: true, required: true, dropDups: true },
    name: String,
    category: String,
    merchant: String,
    image: String,
    status: { type: Number, default: 0 },
    url: String,
    descrition: String,
    price: { type: Number, default: 0 },
    sale: { type: Number, default: 0 },
    discount: { type: Number, default: 0 },
    sizes: Array,
    toppings: Array,
}
```
### Oder Schema
```
{
    user: mongoose.Schema.Types.ObjectId,
    cart: Array,
    selectedDiscount: String,
    total: Number,
    shipping: Boolean,
    address: Object,
    shippingTime: Object,
    note: String,
    shop: Object,
    status: { type: Number, default: 0 },
}
```