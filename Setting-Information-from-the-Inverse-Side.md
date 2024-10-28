
> ### Setting Information from the Inverse Side
> So far, you've updated the relationship by calling `$product->setCategory($category)`. This is no accident! Each relationship has two sides: in this example, Product.category is the owning side and Category.products is the inverse side.
> 
> To update a relationship in the database, you must set the relationship on the owning side. The owning side is always where the ManyToOne mapping is set (for a ManyToMany relation, you can choose which side is the owning side).
> 
> Does this mean it's not possible to call `$category->addProduct()` or `$category->removeProduct()` to update the database? Actually, it is possible, thanks to some clever code that the make:entity command generated:
> 
> ```php
> // src/Entity/Category.php
> 
> // ...
> class Category
> {
> // ...
> 
>     public function addProduct(Product $product): self
>     {
>         if (!$this->products->contains($product)) {
>             $this->products[] = $product;
>             $product->setCategory($this);
>         }
> 
>         return $this;
>     }
> }
> ```
> The key is `$product->setCategory($this)`, which sets the owning side. Thanks, to this, when you save, the relationship will update in the database.
> 
> What about removing a Product from a Category? The make:entity command also generated a removeProduct() method:
> 
> ```php
> // src/Entity/Category.php
> namespace App\Entity;
> 
> // ...
> class Category
> {
> // ...
> 
>     public function removeProduct(Product $product): self
>     {
>         if ($this->products->contains($product)) {
>             $this->products->removeElement($product);
>             // set the owning side to null (unless already changed)
>             if ($product->getCategory() === $this) {
>                 $product->setCategory(null);
>             }
>         }
> 
>         return $this;
>     }
> }
> ```
> Thanks to this, if you call `$category->removeProduct($product)`, the category_id on that Product will be set to null in the database.
>

> [!WARNING]
> Please be aware that the inverse side could be associated with a large amount of records. I.e. there could be a large amount of products with the same category. In this case `$this->products->contains($product)` could lead to unwanted database requests and very high memory consumption with the risk of hard to debug "Out of memory" errors.
>
> So make sure if you need an inverse side and check if the generated code could lead to such issues.

> 
> But, instead of setting the category_id to null, what if you want the Product to be deleted if it becomes "orphaned" (i.e. without a Category)? To choose that behavior, use the orphanRemoval option inside Category:
> 
> ```php
> // src/Entity/Category.php
> 
> // ...
> 
> #[ORM\OneToMany(targetEntity: Product::class, mappedBy: 'category', orphanRemoval: true)]
> private array $products;
> ```
> Thanks to this, if the Product is removed from the Category, it will be removed from the database entirely.

[Source](https://symfony.com/doc/current/doctrine/associations.html#setting-information-from-the-inverse-side)
