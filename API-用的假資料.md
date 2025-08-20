1. 新增訂單

   (POST) http://localhost:8000/api/orders
   ```json
    {
      "channel_id": 1,
      "order_number": "TEST12345",
      "order_date": "2025-08-07T10:00:00Z",
      "recipient": {
        "name": "測試用戶",
        "phone": "0912345678",
        "address": "台北市"
      },
      "shipments": [
        {
          "shipment_number": "S0001",
          "shipping_date": "2025-08-08",
          "status": "pending",
          "items": [
            {
              "product_name": "測試商品 A",
              "sku": "SKU123",
              "quantity": 2,
              "unit_price": 99.5
            }
          ]
        }
      ]
    }
   ```

2. 匯入訂單

   (POST) http://localhost:8000/api/orders/import

   * Momo 
      ```json
      [
        {
          "order_number": "M12345",
          "order_date": "2025-08-01T10:00:00Z",
          "recipient": {
            "name": "王小明",
            "phone": "0912345678",
            "address": "台北市中山區"
          },
          "invoice_code": "INV0001",
          "shipments": [
            {
              "shipment_number": "S12345",
              "status": "pending",
              "items": [
                { "product_name": "牙膏", "sku": "A001", "quantity": 2, "unit_price": 50 }
              ]
            }
          ]
        }
      ]

      ```

   * Amazon
      ```json
      [
        {
          "order_number": "A99999",
          "order_date": "2025-08-03T13:30:00Z",
          "recipient": {
            "name": "John Doe",
            "phone": "555-1234",
            "address": "123 Amazon Road"
          },
          "shipping_date": "2025-08-05",
          "buyer_email": "john@example.com",
          "shipments": [
            {
              "shipment_number": "AZ-0001",
              "status": "shipped",
              "items": [
                {
                  "product_name": "USB Cable",
                  "sku": "USB123",
                  "quantity": 1,
                  "unit_price": 12.5
                }
              ]
            }
          ]
        }
      ]
      ```

   * HKTVmall
      ```json
      [
        {
          "order_number": "H00001",
          "order_date": "2025-08-02T09:00:00Z",
          "recipient": {
            "name": "陳小姐",
            "phone": "88889999",
            "address": "香港銅鑼灣"
          },
          "member_id": "HKTV123456",
          "note": "客戶要求包裝",
          "shipments": [
            {
              "shipment_number": "HK-0001",
              "status": "pending",
              "items": [
                {
                  "product_name": "面膜",
                  "sku": "MASK001",
                  "quantity": 3,
                  "unit_price": 80
                }
              ]
            }
          ]
        }
      ]
      ```