# 🔎About the feature
Here you can browse and manage augmentation products. The goal is to keep an updated database of discontinued and commercialy available human augmentations. Don't worry though! DIY projects, custom builds and one offs are not left behind: you can add to the list!

# 🕹Tutorial
## Adding custom products

- Tap the "+" button. And you will see a product editing page with many empty fields.

- Tap the fields to fill in the details. Start with a name. Then enter a valid URL to an online .png or .jpg image and see it appear in the preview. You can also add an info link.

- Once you are done filling in the characteristics, you can close the window and your new product should be there in the list.

## Editing a custom product

- Tap an added product to open its info page.

- Tap the pencil button by the image to edit the information. Once you're done you can close the page.

# 🛠Technical information
The Products list is a nice way to browse your options but most importantly it is the database that upgrades in [My Upgrades](https://github.com/AxelFougues/ZINC-public-resources/wiki/My-Upgrades) as well as other features reference.

⚠️ Deleting a poduct referenced by a use upgrade will result in the upgrade having an "Unknown" product. Test results won't be lost but they won't be visible until a product with the corresponding attributes is assigned.

Products do not currently have a dedicated unique id. The readable name proberty is checked to be unique upon creation amd serves this purpose.

#### Product anatomy:
```
//Product data
 - readableName: The literal product name, is and should remain unique.
 - url: A link to the product's web page
 - imageUrl: A link to an online image of the product. For performance and aesthetics  ZINC contains local images for most pre-loaded products and will preferentialy use those.
 - isCustom: Has this product been added by the user.
 - xSizeMM, ySizeMM, zSizeMM: Dimensions of the product in millimeters.
 - typicalInfo: The standard NFC chip information for products clwith the "HF" tag. Used mostly for product matching when scanning NFC tags.
 - typicalIC: References the readableName of an internal IC database. For products with the "HF" tag. Used mostly for product matching when scanning NFC tags.
 - Brands: List of references to readableName of an internal Brands database.
 - tags: List of tags defining the products capabilities. These are important since they are used to hide or enable options within other features such as haptic tests for magnets.
```
#### Product tags
```
none = 0,
    LF = 1 << 0,
    HF = 1 << 1,
    led = 1 << 2,
    glow = 1 << 3,
    magnet = 1 << 4,
    sensor = 1 << 5,
    payment = 1 << 6
```