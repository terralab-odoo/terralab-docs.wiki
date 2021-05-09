We support two primary ways to create a TerraLab Sales Order.

## Option A: Processing a Sales Order before submitting Samples

1. Create empty Sales Order with **Quotation (draft)** status
2. Add TerraLab Products as order lines
3. Send order so that its status becomes **Quotation Sent (sent)**
4. Accept order so that its status becomes **Sales Order (sale)**
5. Edit the order
6. Add one or more TerraLab **Samples** to the order
7. Add one or more TerraLab **Products** to each Sample
8. Save the order

At this point, TerraLab generates all Tests and Tests Variables related to the order. You can now proceed to enter Test Variable values.

## Option B: Submitting Samples while creating a Sales Order

1. Create empty Sales Order with **Quotation (draft)** status
2. Add one or more TerraLab **Samples** to the order
3. Add one or more TerraLab **Products** to each Sample
4. Save the order

At this point, TerraLab automatically generates order lines for each added test product. TerraLab also generates all Tests and Tests Variables related to the order. You can now proceed to process the order further and enter Test Variable values.

## Editing TerraLab Samples and Tests in existing orders

When you *add* more TerraLab Samples or TerraLab Products to an existing order, TerraLab acts depending on the order status:

If the order status is Quotation (draft) or Quotation Sent (sent), TerraLab automatically generates order lines for all added products. TerraLab also generates Tests and Test Variables for added products.

If the order status is anything else, TerraLab won't generate new order lines, but it will generate Tests and Test Variables for added products.

If you **remove** TerraLab Samples or TerraLab Products from an existing order, TerraLab does not remove anything automatically. You must make sure that the order lines, tests and test variables are correctly configured.

