# ByteBites Class Design

```mermaid
classDiagram
    class MenuItem {
        - name: str
        - price: float
        - category: str
        - popularity_rating: int
        + get_details() dict
    }

    class Food {
    }

    class Drinks {
    }

    class Desserts {
    }

    class Menus {
        - items: list
        + add_item(item: MenuItem) None
        + filter_by_category(category: str) list
        + get_popular(top_n: int) list
    }

    class Customer {
        - name: str
        - purchase_history: list
        + add_to_history(order: Order) None
    }

    class Order {
        - customer: Customer
        - items: list
        - allergies: list
        - discount: float
        + add_item(item: MenuItem) None
        + compute_total() float
        + get_bill() dict
    }

    MenuItem <|-- Food
    MenuItem <|-- Drinks
    MenuItem <|-- Desserts

    Menus "1" o-- "0..*" MenuItem : aggregates

    Customer "1" --> "0..*" Order : places

    Order "1" o-- "1..*" MenuItem : contains
```

---

## Python Code

```python
class MenuItem:
    def __init__(self, name, price, category, popularity_rating):
        self.name = name
        self.price = price
        self.category = category
        self.popularity_rating = popularity_rating

    def get_details(self):
        return {
            "name": self.name,
            "price": self.price,
            "category": self.category,
            "popularity_rating": self.popularity_rating
        }


class Food(MenuItem):
    pass


class Drinks(MenuItem):
    pass


class Desserts(MenuItem):
    pass


class Menus:
    def __init__(self):
        self.items = []

    def add_item(self, item):
        self.items.append(item)

    def filter_by_category(self, category):
        return [item for item in self.items if item.category == category]

    def get_popular(self, top_n=3):
        sorted_items = sorted(self.items, key=lambda x: x.popularity_rating, reverse=True)
        return sorted_items[:top_n]


class Customer:
    def __init__(self, name):
        self.name = name
        self.purchase_history = []

    def add_to_history(self, order):
        self.purchase_history.append(order)


class Order:
    def __init__(self, customer):
        self.customer = customer
        self.items = []
        self.allergies = []
        self.discount = 0.0

    def add_item(self, item):
        self.items.append(item)

    def compute_total(self):
        subtotal = sum(item.price for item in self.items)
        return round(subtotal * (1 - self.discount), 2)

    def get_bill(self):
        return {
            "customer": self.customer.name,
            "items": [item.get_details() for item in self.items],
            "discount": self.discount,
            "total": self.compute_total()
        }
```
