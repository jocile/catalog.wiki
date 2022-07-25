## Packages and class StarUML Diagram

![Class diagram](http://www.plantuml.com/plantuml/svg/tLNRRjiy3BxtKmZuRv8VoHwWI8EaJRPrABgYMHz0jTXKc6Dvaboq2FBkenpJSLG9qGuNsroWYCYF8lc9XvcnNDjwKsGLpx_oDJ0ehRGI3FjlqNpRh96yibkjH9rRDfcmLZATRhCnauATiMjLhZFMVcDMyWsWT6MrF98BCBcMbPMg3AahBNDdjr3rGm4zXToixtKHl95RPt5LOYAbxIboLAoLnaoS6TZ9vLxmEitEpplSx0DO2_fmNdddUL7CzTfSAdIWCNtLqzqeNxKZiiWPihMN_3XNkGQyHCnjCBsw4hxMvJLRSCj_DlfAmore8uqT3Dcpag83e-Q-SKYA7VvHnGYh3iMI5zoOBlt5byzfQMFel_qfcb2eR36Ilx5OCUnf2Za10Ww93wGOkIH7lOn6JVYZVQmZ5zYmkwndkI_UuT5x6z3FQ8iJugBvjiTCh_PgnxQ6IXbfNH-SaVgkatN-7cKfy76njgwbiPE3-waFkKN_Ob3XVuwS3vaxH_4NhrS2Kn-oEp0L4WFB9faWNg9Qsu6mAWNUTbyoN4015aAnk6QQPZklRM8KaluqXuHC9f4CabaaWrGQ2P_AOmTFvp5Ge-_W9OUcu0sLALggMkTme-nxLPTYIGYSrNSrNhU1JkIcTXG_sFStsu0nw7FOFQERmG_SGEzcUB5G2iDy1tY_XmxUssy_tSQ3_JTlFg__A5wi7gAXwxwsi09LSypdFzfNOMf8cqxEdzWlbx_MC4HDg6DMbfU2Qx7KMkbjrgulvWePVsqgT3V6fOR-GJEKsDeqehQEmPcHe5VOVL75xPFRSu4zHgkFLjxEw-EkRpvYb0LWW4_kHvieTUq0HYCDtsgCs6-eRiHArrFBvjjc4lFHZpo7julhqCwVAduGJmysNKqb6EqoMjNi__6uiyoED_6H3iy1DHsZbdGh7K9ARukdw4aKLeUZ3jyGH_Y4dexcDF3Du8q1_GqGD21GC9yuf3Tq_44KVxWuks5CcBmWD4mA8PDPyKPkDDOuY7p5WTJWgUwFvvY3HMT8c8hJ9d5EPb2AUbDy1m00)

### StarUML code

```
@startuml
package entities #DDDDDD{
entity Product << entity >>{
- id : Long
        - name : String
        - description : String
        - price : Double
        - imgUrl : String
        - date : Instant
        - categories : Set<Category>
==
        @Getter
        @Setter
        @AllArgsConstructor
        @NoArgsConstructor
}
entity Category <<entity>>{
- id : Long
        - name : String
        - createdAt : Instant
        - updatedAt : Instant
==
@Data
        @AllArgsConstructor
        @NoArgsConstructor
prePersist() void
        preUpdate() void
}
}
package dto #DDDDDD{
class CategoryDTO{
- id : Long
        - name : String
==
@Getter
        @Setter
        @AllArgsConstructor
        @NoArgsConstructor
}
class ProductDTO{
- id : Long
        - name : String
        - description : String
        - price : Double
        - imgUrl : String
        - date : Instant
        - categories : Set<CategoryDTO>
==
@Getter
        @Setter
        @NoArgsConstructor
ProductDTO(id,name,description,price,imgUrl,date)
        ProductDTO(entity)
}
}
package services #BBBBBB{
class ProductService{
- repository : ProductRepository
        findAll() List<ProductDTO>
        findAllPaged(pageable) Page<ProductDTO>
        findById(id) ResponseEntity<ProductDTO>
        insert(dto) ResponseEntity<ProductDTO>
        update(dto) ResponseEntity<ProductDTO>
        delete(id) ResponseEntity<void>
}
class CategoryService{
- repository : CategoryRepository
        findAll() List<CategoryDTO>
        findAllPaged(pageable) Page<CategoryDTO>
        findById(id) ResponseEntity<CategoryDTO>
        insert(dto) ResponseEntity<CategoryDTO>
        update(dto) ResponseEntity<ategoryDTO>
        delete(id) ResponseEntity<void>
}
package services.exceptions{
class ResourceNotFoundException <<RuntimeException>>{
ResourceNotFoundException(String message)
}
class DatabaseException <extends RuntimeException>{
DatabaseException(String message)
}
}
}
package resources #AAAAAA{
class ProductResource{
- service : ProducService
        findAll() ResponseEntityPage<ProductDTO>
        findById(id) ResponseEntity<ProductDTO>
        insert(dto) ResponseEntity<ProductDTO>
        update(dto) ResponseEntity<ProductDTO>
        delete(id) ResponseEntity<void>
}
class CategoryResource{
- service : CategoryService
        findAll() ResponseEntityPage<CategoryDTO>
        findById(id) ResponseEntity<CategoryDTO>
        insert(dto) ResponseEntity<CategoryDTO>
        update(dto) ResponseEntity<CategoryDTO>
        delete(id) ResponseEntity<void>
}
package Resources.exceptions{
class StandardError{
Instant timestamp
  - Integer status
  - String error
  - String message
  - String path
==
@NoArgsConstructor
@Getter
@Setter
}
class ResourceExceptionHandler{
handleEntityNotFound(e,,request)
}
}
}
package repositories #EEEEEE{
interface ProductRepository <extends JpaRepository>
interface CategoryRepository <extends JpaRepository>
}

Product *-- Category
    ProductDTO *-- CategoryDTO
    ProductDTO *-- Product
    ProductDTO *-- Category
    CategoryDTO *-- Category
    ProductService *-- Category
    ProductService *-- Product
    ProductService *-- CategoryDTO
    ProductService *-- ProductDTO
    ProductService *-- CategoryRepository
    ProductService *-- ProductRepository
    ProductService *-- DatabaseException
    ProductService *-- ResourceNotFoundException
    ProductResource *-- ProductDTO
    ProductResource *-- ProductService
    CategoryService *-- Category
    CategoryService *-- CategoryDTO
    CategoryService *-- CategoryRepository
    CategoryService *-- DatabaseException
    CategoryService *-- ResourceNotFoundException
    CategoryResource *-- CategoryDTO
    CategoryResource *-- CategoryService
    CategoryResource *-- EntityNotFoundException
    CategoryResource *-- StandardError
    ResourceExceptionHandler *-- DatabaseException
    ResourceExceptionHandler *-- ResourceNotFoundException
@enduml
```

## References
:link:  [PlantUML home](https://plantuml.com/)\
:link:  [PlantUML web server](http://www.plantuml.com/plantuml/uml/SyfFKj2rKt3CoKnELR1Io4ZDoSa70000)