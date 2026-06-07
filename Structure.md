````
erp/
│
├── 📁 .github/                                         # GitHub Actions & Templates
│   ├── 📁 ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── feature_request.md
│   │   └── architectural_proposal.md
│   ├── 📁 PULL_REQUEST_TEMPLATE/
│   │   └── pull_request_template.md
│   └── 📁 workflows/
│       ├── ci.yml                                      # Continuous Integration
│       ├── cd-backend.yml                              # Deploy Backend to K8s
│       ├── cd-web.yml                                  # Deploy Web to Vercel/Netlify
│       ├── cd-mobile.yml                               # Build & Deploy to App Stores
│       ├── security-scan.yml                           # Snyk/Dependabot
│       ├── performance-test.yml                        # K6 load testing
│       └── docs-deploy.yml                             # Deploy documentation
│
├── 📁 backend/                                         # Spring Boot Microservices
│   │
│   ├── 📁 gradle/                                      # Gradle wrapper
│   │   └── wrapper/
│   │       ├── gradle-wrapper.jar
│   │       └── gradle-wrapper.properties
│   │
│   ├── 📁 buildSrc/                                    # Shared build logic
│   │   ├── build.gradle.kts
│   │   └── 📁 src/main/kotlin/
│   │       ├── dependencies.kt
│   │       ├── versions.kt
│   │       └── plugins.kt
│   │
│   ├── 📁 config/                                      # Shared configuration
│   │   ├── 📁 service-registry/                        # Eureka (Service Discovery)
│   │   │   ├── src/main/java/com/erp/registry/
│   │   │   │   └── ServiceRegistryApplication.java
│   │   │   └── build.gradle.kts
│   │   │
│   │   ├── 📁 config-server/                           # Spring Cloud Config
│   │   │   ├── src/main/resources/
│   │   │   │   ├── application.yml
│   │   │   │   ├── auth-service.yml
│   │   │   │   ├── customer-service.yml
│   │   │   │   └── ...
│   │   │   └── build.gradle.kts
│   │   │
│   │   └── 📁 api-gateway/                             # Spring Cloud Gateway
│   │       ├── src/main/java/com/erp/gateway/
│   │       │   ├── GatewayApplication.java
│   │       │   ├── 📁 config/
│   │       │   │   ├── RateLimiterConfig.java
│   │       │   │   ├── CircuitBreakerConfig.java
│   │       │   │   └── SecurityConfig.java
│   │       │   ├── 📁 filter/
│   │       │   │   ├── JwtAuthenticationFilter.java
│   │       │   │   ├── DeviceTypeFilter.java
│   │       │   │   └── RequestLoggingFilter.java
│   │       │   └── 📁 handler/
│   │       │       └── FallbackHandler.java
│   │       └── build.gradle.kts
│   │
│   ├── 📁 services/                                    # Microservices
│   │   │
│   │   ├── 📁 auth-service/                            # Port: 8081
│   │   │   ├── src/main/java/com/erp/auth/
│   │   │   │   ├── AuthServiceApplication.java
│   │   │   │   ├── 📁 controller/
│   │   │   │   │   ├── AuthController.java            # REST endpoints
│   │   │   │   │   └── AuthGraphQLController.java     # GraphQL mutations
│   │   │   │   ├── 📁 service/
│   │   │   │   │   ├── AuthService.java
│   │   │   │   │   ├── JwtService.java
│   │   │   │   │   ├── RefreshTokenService.java
│   │   │   │   │   └── OAuth2Service.java             # Google/GitHub login
│   │   │   │   ├── 📁 domain/
│   │   │   │   │   ├── User.java
│   │   │   │   │   ├── Role.java
│   │   │   │   │   ├── Permission.java
│   │   │   │   │   ├── RefreshToken.java
│   │   │   │   │   └── Tenant.java
│   │   │   │   ├── 📁 repository/
│   │   │   │   │   ├── UserRepository.java
│   │   │   │   │   ├── RoleRepository.java
│   │   │   │   │   └── RefreshTokenRepository.java
│   │   │   │   ├── 📁 dto/
│   │   │   │   │   ├── request/
│   │   │   │   │   │   ├── LoginRequest.java
│   │   │   │   │   │   ├── RegisterRequest.java
│   │   │   │   │   │   └── RefreshTokenRequest.java
│   │   │   │   │   └── response/
│   │   │   │   │       ├── AuthResponse.java
│   │   │   │   │       └── UserInfoResponse.java
│   │   │   │   ├── 📁 security/
│   │   │   │   │   ├── PasswordEncoderConfig.java
│   │   │   │   │   ├── JwtAuthenticationEntryPoint.java
│   │   │   │   │   └── DeviceType.java               # Enum: WEB, MOBILE, TABLET
│   │   │   │   ├── 📁 event/
│   │   │   │   │   ├── UserLoggedInEvent.java
│   │   │   │   │   ├── UserRegisteredEvent.java
│   │   │   │   │   └── listeners/
│   │   │   │   │       └── AuditEventListener.java
│   │   │   │   └── 📁 exception/
│   │   │   │       ├── InvalidCredentialsException.java
│   │   │   │       └── TokenExpiredException.java
│   │   │   ├── src/main/resources/
│   │   │   │   ├── application.yml
│   │   │   │   ├── application-dev.yml
│   │   │   │   ├── application-prod.yml
│   │   │   │   ├── 📁 db/migration/
│   │   │   │   │   ├── V1__create_users_table.sql
│   │   │   │   │   ├── V2__create_roles_table.sql
│   │   │   │   │   ├── V3__create_permissions_table.sql
│   │   │   │   │   ├── V4__create_user_roles_table.sql
│   │   │   │   │   ├── V5__create_refresh_tokens_table.sql
│   │   │   │   │   └── V6__create_tenants_table.sql
│   │   │   │   ├── 📁 graphql/
│   │   │   │   │   └── auth.graphqls
│   │   │   │   └── 📁 i18n/
│   │   │   │       ├── messages_en.properties
│   │   │   │       └── messages_ar.properties
│   │   │   ├── src/test/java/com/erp/auth/
│   │   │   │   ├── 📁 unit/
│   │   │   │   │   ├── JwtServiceTest.java
│   │   │   │   │   └── AuthServiceTest.java
│   │   │   │   ├── 📁 integration/
│   │   │   │   │   └── AuthControllerIntegrationTest.java
│   │   │   │   └── 📁 e2e/
│   │   │   │       └── LoginFlowTest.java
│   │   │   ├── build.gradle.kts
│   │   │   └── Dockerfile
│   │   │
│   │   ├── 📁 customer-service/                       # Port: 8082
│   │   │   ├── src/main/java/com/erp/customer/
│   │   │   │   ├── CustomerServiceApplication.java
│   │   │   │   ├── 📁 controller/
│   │   │   │   │   ├── CustomerController.java
│   │   │   │   │   └── CustomerGraphQLController.java
│   │   │   │   ├── 📁 service/
│   │   │   │   │   ├── CustomerService.java
│   │   │   │   │   ├── CustomerExportService.java    # CSV/PDF export
│   │   │   │   │   └── CustomerImportService.java    # Bulk import
│   │   │   │   ├── 📁 domain/
│   │   │   │   │   ├── Customer.java
│   │   │   │   │   ├── CustomerCategory.java
│   │   │   │   │   ├── Address.java
│   │   │   │   │   ├── ContactPerson.java
│   │   │   │   │   └── CustomerNote.java
│   │   │   │   ├── 📁 repository/
│   │   │   │   │   ├── CustomerRepository.java
│   │   │   │   │   ├── CustomerCategoryRepository.java
│   │   │   │   │   └── CustomerNoteRepository.java
│   │   │   │   ├── 📁 spec/
│   │   │   │   │   └── CustomerSpecifications.java   # Dynamic queries
│   │   │   │   ├── 📁 dto/
│   │   │   │   │   ├── request/
│   │   │   │   │   │   ├── CreateCustomerRequest.java
│   │   │   │   │   │   ├── UpdateCustomerRequest.java
│   │   │   │   │   │   └── SearchCustomerRequest.java
│   │   │   │   │   └── response/
│   │   │   │   │       ├── CustomerResponse.java
│   │   │   │   │       └── CustomerSummaryResponse.java
│   │   │   │   ├── 📁 mapper/
│   │   │   │   │   └── CustomerMapper.java           # MapStruct
│   │   │   │   ├── 📁 validator/
│   │   │   │   │   └── CustomerValidator.java
│   │   │   │   ├── 📁 events/
│   │   │   │   │   ├── CustomerCreatedEvent.java
│   │   │   │   │   ├── CustomerUpdatedEvent.java
│   │   │   │   │   └── CustomerDeletedEvent.java
│   │   │   │   └── 📁 exception/
│   │   │   │       ├── CustomerNotFoundException.java
│   │   │   │       └── DuplicateEmailException.java
│   │   │   ├── src/main/resources/
│   │   │   │   ├── application.yml
│   │   │   │   ├── 📁 db/migration/
│   │   │   │   │   ├── V1__create_customers_table.sql
│   │   │   │   │   ├── V2__create_customer_categories_table.sql
│   │   │   │   │   ├── V3__create_addresses_table.sql
│   │   │   │   │   ├── V4__create_contact_persons_table.sql
│   │   │   │   │   └── V5__create_customer_notes_table.sql
│   │   │   │   └── 📁 graphql/
│   │   │   │       └── customer.graphqls
│   │   │   ├── src/test/
│   │   │   ├── build.gradle.kts
│   │   │   └── Dockerfile
│   │   │
│   │   ├── 📁 product-service/                       # Port: 8083
│   │   │   ├── src/main/java/com/erp/product/
│   │   │   │   ├── ProductServiceApplication.java
│   │   │   │   ├── 📁 controller/
│   │   │   │   │   ├── ProductController.java
│   │   │   │   │   └── ProductGraphQLController.java
│   │   │   │   ├── 📁 service/
│   │   │   │   │   ├── ProductService.java
│   │   │   │   │   ├── CategoryService.java
│   │   │   │   │   ├── BarcodeService.java
│   │   │   │   │   └── PriceHistoryService.java
│   │   │   │   ├── 📁 domain/
│   │   │   │   │   ├── Product.java
│   │   │   │   │   ├── Category.java
│   │   │   │   │   ├── ProductImage.java
│   │   │   │   │   ├── PriceHistory.java
│   │   │   │   │   ├── SupplierProduct.java
│   │   │   │   │   └── ProductAttribute.java
│   │   │   │   ├── 📁 repository/
│   │   │   │   │   ├── ProductRepository.java
│   │   │   │   │   ├── CategoryRepository.java
│   │   │   │   │   ├── PriceHistoryRepository.java
│   │   │   │   │   └── ProductImageRepository.java
│   │   │   │   ├── 📁 elasticsearch/
│   │   │   │   │   ├── ProductSearchRepository.java
│   │   │   │   │   └── ProductDocument.java
│   │   │   │   ├── 📁 dto/
│   │   │   │   │   ├── request/
│   │   │   │   │   │   ├── CreateProductRequest.java
│   │   │   │   │   │   ├── UpdateProductRequest.java
│   │   │   │   │   │   └── SearchProductRequest.java
│   │   │   │   │   └── response/
│   │   │   │   │       ├── ProductResponse.java
│   │   │   │   │       └── ProductStockResponse.java
│   │   │   │   ├── 📁 mapper/
│   │   │   │   │   └── ProductMapper.java
│   │   │   │   └── 📁 exception/
│   │   │   │       ├── ProductNotFoundException.java
│   │   │   │       └── InsufficientStockException.java
│   │   │   ├── src/main/resources/
│   │   │   │   ├── application.yml
│   │   │   │   ├── 📁 db/migration/
│   │   │   │   │   ├── V1__create_products_table.sql
│   │   │   │   │   ├── V2__create_categories_table.sql
│   │   │   │   │   ├── V3__create_product_images_table.sql
│   │   │   │   │   ├── V4__create_price_history_table.sql
│   │   │   │   │   └── V5__create_product_attributes_table.sql
│   │   │   │   └── 📁 graphql/
│   │   │   │       └── product.graphqls
│   │   │   ├── build.gradle.kts
│   │   │   └── Dockerfile
│   │   │
│   │   ├── 📁 inventory-service/                     # Port: 8084
│   │   │   ├── src/main/java/com/erp/inventory/
│   │   │   │   ├── InventoryServiceApplication.java
│   │   │   │   ├── 📁 controller/
│   │   │   │   │   ├── InventoryController.java
│   │   │   │   │   └── InventoryGraphQLController.java
│   │   │   │   ├── 📁 service/
│   │   │   │   │   ├── StockService.java
│   │   │   │   │   ├── WarehouseService.java
│   │   │   │   │   ├── StockMovementService.java
│   │   │   │   │   ├── ReorderService.java           # Auto-reorder logic
│   │   │   │   │   └── StockAlertService.java
│   │   │   │   ├── 📁 domain/
│   │   │   │   │   ├── Stock.java
│   │   │   │   │   ├── Warehouse.java
│   │   │   │   │   ├── StockMovement.java
│   │   │   │   │   ├── StockAlert.java
│   │   │   │   │   ├── StockReservation.java
│   │   │   │   │   └── StockAdjustment.java
│   │   │   │   ├── 📁 repository/
│   │   │   │   │   ├── StockRepository.java
│   │   │   │   │   ├── WarehouseRepository.java
│   │   │   │   │   ├── StockMovementRepository.java
│   │   │   │   │   └── StockAlertRepository.java
│   │   │   │   ├── 📁 events/
│   │   │   │   │   ├── StockUpdatedEvent.java
│   │   │   │   │   ├── LowStockEvent.java
│   │   │   │   │   └── OutOfStockEvent.java
│   │   │   │   ├── 📁 scheduler/
│   │   │   │   │   └── StockCheckScheduler.java
│   │   │   │   └── 📁 exception/
│   │   │   │       └── StockNotFoundException.java
│   │   │   ├── src/main/resources/
│   │   │   │   ├── application.yml
│   │   │   │   ├── 📁 db/migration/
│   │   │   │   │   ├── V1__create_stocks_table.sql
│   │   │   │   │   ├── V2__create_warehouses_table.sql
│   │   │   │   │   ├── V3__create_stock_movements_table.sql
│   │   │   │   │   ├── V4__create_stock_alerts_table.sql
│   │   │   │   │   └── V5__create_stock_reservations_table.sql
│   │   │   │   └── 📁 graphql/
│   │   │   │       └── inventory.graphqls
│   │   │   ├── build.gradle.kts
│   │   │   └── Dockerfile
│   │   │
│   │   ├── 📁 invoice-service/                       # Port: 8085
│   │   │   ├── src/main/java/com/erp/invoice/
│   │   │   │   ├── InvoiceServiceApplication.java
│   │   │   │   ├── 📁 controller/
│   │   │   │   │   ├── InvoiceController.java
│   │   │   │   │   └── InvoiceGraphQLController.java
│   │   │   │   ├── 📁 service/
│   │   │   │   │   ├── InvoiceService.java
│   │   │   │   │   ├── PaymentService.java
│   │   │   │   │   ├── PdfGenerationService.java
│   │   │   │   │   └── InvoiceNumberGenerator.java
│   │   │   │   ├── 📁 domain/
│   │   │   │   │   ├── Invoice.java
│   │   │   │   │   ├── InvoiceItem.java
│   │   │   │   │   ├── Payment.java
│   │   │   │   │   ├── PaymentMethod.java
│   │   │   │   │   ├── InvoiceStatus.java
│   │   │   │   │   └── Tax.java
│   │   │   │   ├── 📁 repository/
│   │   │   │   │   ├── InvoiceRepository.java
│   │   │   │   │   ├── InvoiceItemRepository.java
│   │   │   │   │   └── PaymentRepository.java
│   │   │   │   ├── 📁 pdf/
│   │   │   │   │   ├── PdfGenerator.java
│   │   │   │   │   └── invoice-template.html
│   │   │   │   ├── 📁 events/
│   │   │   │   │   ├── InvoiceCreatedEvent.java
│   │   │   │   │   ├── InvoicePaidEvent.java
│   │   │   │   │   └── InvoiceOverdueEvent.java
│   │   │   │   └── 📁 exception/
│   │   │   │       └── InvoiceNotFoundException.java
│   │   │   ├── src/main/resources/
│   │   │   │   ├── application.yml
│   │   │   │   ├── 📁 db/migration/
│   │   │   │   │   ├── V1__create_invoices_table.sql
│   │   │   │   │   ├── V2__create_invoice_items_table.sql
│   │   │   │   │   ├── V3__create_payments_table.sql
│   │   │   │   │   └── V4__create_taxes_table.sql
│   │   │   │   └── 📁 graphql/
│   │   │   │       └── invoice.graphqls
│   │   │   ├── build.gradle.kts
│   │   │   └── Dockerfile
│   │   │
│   │   ├── 📁 order-service/                         # Port: 8086
│   │   │   └── ... (similar structure)
│   │   │
│   │   ├── 📁 notification-service/                  # Port: 8087
│   │   │   ├── src/main/java/com/erp/notification/
│   │   │   │   ├── NotificationServiceApplication.java
│   │   │   │   ├── 📁 controller/
│   │   │   │   │   └── NotificationController.java
│   │   │   │   ├── 📁 service/
│   │   │   │   │   ├── EmailService.java
│   │   │   │   │   ├── SmsService.java               # Twilio
│   │   │   │   │   ├── PushNotificationService.java  # Firebase
│   │   │   │   │   ├── WebSocketService.java
│   │   │   │   │   └── InAppNotificationService.java
│   │   │   │   ├── 📁 domain/
│   │   │   │   │   ├── Notification.java
│   │   │   │   │   ├── NotificationChannel.java
│   │   │   │   │   ├── NotificationTemplate.java
│   │   │   │   │   └── UserNotificationPreference.java
│   │   │   │   ├── 📁 repository/
│   │   │   │   │   ├── NotificationRepository.java
│   │   │   │   │   └── NotificationTemplateRepository.java
│   │   │   │   ├── 📁 listeners/
│   │   │   │   │   ├── StockEventListener.java
│   │   │   │   │   ├── InvoiceEventListener.java
│   │   │   │   │   └── OrderEventListener.java
│   │   │   │   └── 📁 config/
│   │   │   │       ├── FirebaseConfig.java
│   │   │   │       ├── TwilioConfig.java
│   │   │   │       └── WebSocketConfig.java
│   │   │   ├── src/main/resources/
│   │   │   │   ├── application.yml
│   │   │   │   ├── 📁 db/migration/
│   │   │   │   │   ├── V1__create_notifications_table.sql
│   │   │   │   │   ├── V2__create_notification_templates_table.sql
│   │   │   │   │   └── V3__create_user_notification_preferences_table.sql
│   │   │   │   └── 📁 templates/
│   │   │   │       ├── email/
│   │   │   │       │   ├── invoice-created.html
│   │   │   │       │   ├── low-stock.html
│   │   │   │       │   └── welcome.html
│   │   │   │       └── sms/
│   │   │   │           └── order-status.txt
│   │   │   ├── build.gradle.kts
│   │   │   └── Dockerfile
│   │   │
│   │   └── 📁 report-service/                        # Port: 8088
│   │       ├── src/main/java/com/erp/report/
│   │       │   ├── ReportServiceApplication.java
│   │       │   ├── 📁 controller/
│   │       │   │   └── ReportController.java
│   │       │   ├── 📁 service/
│   │       │   │   ├── SalesReportService.java
│   │       │   │   ├── InventoryReportService.java
│   │       │   │   ├── FinancialReportService.java
│   │       │   │   └── ExportService.java
│   │       │   ├── 📁 dto/
│   │       │   │   ├── SalesSummary.java
│   │       │   │   ├── InventorySummary.java
│   │       │   │   └── ProfitLossReport.java
│   │       │   ├── 📁 scheduler/
│   │       │   │   └── ReportScheduler.java
│   │       │   └── 📁 cache/
│   │       │       └── ReportCacheManager.java
│   │       ├── src/main/resources/
│   │       │   ├── application.yml
│   │       │   └── 📁 reports/
│   │       │       ├── sales-report.jrxml           # JasperReports
│   │       │       └── inventory-report.jrxml
│   │       ├── build.gradle.kts
│   │       └── Dockerfile
│   │
│   ├── 📁 libs/                                        # Shared libraries
│   │   ├── 📁 common-lib/
│   │   │   ├── src/main/java/com/erp/common/
│   │   │   │   ├── 📁 exception/
│   │   │   │   ├── 📁 dto/
│   │   │   │   ├── 📁 util/
│   │   │   │   └── 📁 annotation/
│   │   │   └── build.gradle.kts
│   │   ├── 📁 security-lib/
│   │   │   ├── src/main/java/com/erp/security/
│   │   │   │   ├── JwtUtil.java
│   │   │   │   ├── RLSHelper.java
│   │   │   │   └── DeviceType.java
│   │   │   └── build.gradle.kts
│   │   └── 📁 messaging-lib/
│   │       ├── src/main/java/com/erp/messaging/
│   │       │   ├── KafkaProducer.java
│   │       │   ├── KafkaConsumer.java
│   │       │   └── EventPublisher.java
│   │       └── build.gradle.kts
│   │
│   ├── 📁 gradle/
│   ├── settings.gradle.kts
│   ├── build.gradle.kts
│   └── docker-compose.yml
│
├── 📁 web/                                             # TanStack Start (Frontend Web)
│   │
│   ├── 📁 app/
│   │   ├── 📁 routes/
│   │   │   ├── __root.tsx
│   │   │   ├── index.tsx
│   │   │   ├── 📁 (auth)/                             # Authenticated routes
│   │   │   │   ├── dashboard.tsx
│   │   │   │   ├── 📁 customers/
│   │   │   │   │   ├── index.tsx
│   │   │   │   │   ├── create.tsx
│   │   │   │   │   ├── [id].tsx
│   │   │   │   │   └── [id]/edit.tsx
│   │   │   │   ├── 📁 products/
│   │   │   │   │   ├── index.tsx
│   │   │   │   │   ├── create.tsx
│   │   │   │   │   ├── [id].tsx
│   │   │   │   │   └── scan.tsx
│   │   │   │   ├── 📁 invoices/
│   │   │   │   │   ├── index.tsx
│   │   │   │   │   ├── create.tsx
│   │   │   │   │   └── [id].tsx
│   │   │   │   ├── 📁 orders/
│   │   │   │   │   ├── index.tsx
│   │   │   │   │   └── [id].tsx
│   │   │   │   ├── 📁 inventory/
│   │   │   │   │   ├── index.tsx
│   │   │   │   │   ├── movements.tsx
│   │   │   │   │   └── alerts.tsx
│   │   │   │   ├── 📁 reports/
│   │   │   │   │   ├── index.tsx
│   │   │   │   │   ├── sales.tsx
│   │   │   │   │   ├── inventory.tsx
│   │   │   │   │   └── financial.tsx
│   │   │   │   ├── 📁 settings/
│   │   │   │   │   ├── index.tsx
│   │   │   │   │   ├── profile.tsx
│   │   │   │   │   ├── users.tsx
│   │   │   │   │   ├── roles.tsx
│   │   │   │   │   └── company.tsx
│   │   │   │   └── 📁 notifications/
│   │   │   │       └── index.tsx
│   │   │   └── 📁 (public)/
│   │   │       ├── login.tsx
│   │   │       ├── register.tsx
│   │   │       ├── forgot-password.tsx
│   │   │       └── reset-password.tsx
│   │   │
│   │   ├── 📁 components/
│   │   │   ├── 📁 ui/
│   │   │   │   ├── Layout.tsx
│   │   │   │   ├── Sidebar.tsx
│   │   │   │   ├── Header.tsx
│   │   │   │   ├── MobileNav.tsx
│   │   │   │   ├── StatsCard.tsx
│   │   │   │   ├── DataTable.tsx
│   │   │   │   ├── SearchBar.tsx
│   │   │   │   ├── DateRangePicker.tsx
│   │   │   │   ├── ExportButton.tsx
│   │   │   │   ├── StatusBadge.tsx
│   │   │   │   ├── LoadingSkeleton.tsx
│   │   │   │   ├── ErrorBoundary.tsx
│   │   │   │   ├── Pagination.tsx
│   │   │   │   ├── Breadcrumbs.tsx
│   │   │   │   └── 📁 modals/
│   │   │   │       ├── ConfirmModal.tsx
│   │   │   │       ├── FilterModal.tsx
│   │   │   │       └── NotificationModal.tsx
│   │   │   ├── 📁 forms/
│   │   │   │   ├── 📁 customer/
│   │   │   │   │   ├── CustomerForm.tsx
│   │   │   │   │   ├── CustomerFormSkeleton.tsx
│   │   │   │   │   └── validation.ts
│   │   │   │   ├── 📁 product/
│   │   │   │   │   ├── ProductForm.tsx
│   │   │   │   │   ├── ProductImageUpload.tsx
│   │   │   │   │   └── validation.ts
│   │   │   │   ├── 📁 invoice/
│   │   │   │   │   ├── InvoiceForm.tsx
│   │   │   │   │   ├── InvoiceItemsTable.tsx
│   │   │   │   │   └── validation.ts
│   │   │   │   └── FormInput.tsx
│   │   │   ├── 📁 charts/
│   │   │   │   ├── SalesChart.tsx
│   │   │   │   ├── InventoryChart.tsx
│   │   │   │   ├── RevenueChart.tsx
│   │   │   │   ├── TopProductsChart.tsx
│   │   │   │   └── ChartConfig.ts
│   │   │   └── 📁 layout/
│   │   │       ├── DashboardLayout.tsx
│   │   │       ├── AuthLayout.tsx
│   │   │       └── PublicLayout.tsx
│   │   │
│   │   ├── 📁 lib/
│   │   │   ├── 📁 graphql/
│   │   │   │   ├── client.ts
│   │   │   │   ├── 📁 queries/
│   │   │   │   │   ├── auth.ts
│   │   │   │   │   ├── customers.ts
│   │   │   │   │   ├── products.ts
│   │   │   │   │   ├── invoices.ts
│   │   │   │   │   ├── inventory.ts
│   │   │   │   │   └── reports.ts
│   │   │   │   ├── 📁 mutations/
│   │   │   │   │   ├── auth.ts
│   │   │   │   │   ├── customers.ts
│   │   │   │   │   ├── products.ts
│   │   │   │   │   └── invoices.ts
│   │   │   │   └── 📁 fragments/
│   │   │   │       ├── customer.fragment.ts
│   │   │   │       ├── product.fragment.ts
│   │   │   │       └── invoice.fragment.ts
│   │   │   ├── 📁 api/
│   │   │   │   ├── axios.ts
│   │   │   │   ├── endpoints.ts
│   │   │   │   └── interceptors.ts
│   │   │   ├── 📁 utils/
│   │   │   │   ├── formatters.ts
│   │   │   │   ├── validators.ts
│   │   │   │   ├── dateUtils.ts
│   │   │   │   ├── exportUtils.ts
│   │   │   │   └── errorHandler.ts
│   │   │   ├── 📁 hooks/
│   │   │   │   ├── useAuth.ts
│   │   │   │   ├── useCustomers.ts
│   │   │   │   ├── useProducts.ts
│   │   │   │   ├── useInvoices.ts
│   │   │   │   ├── useInventory.ts
│   │   │   │   ├── useReports.ts
│   │   │   │   ├── useWebSocket.ts
│   │   │   │   ├── useDebounce.ts
│   │   │   │   ├── useLocalStorage.ts
│   │   │   │   └── usePermissions.ts
│   │   │   ├── 📁 store/
│   │   │   │   ├── authStore.ts
│   │   │   │   ├── uiStore.ts
│   │   │   │   ├── notificationStore.ts
│   │   │   │   └── filterStore.ts
│   │   │   └── 📁 constants/
│   │   │       ├── roles.ts
│   │   │       ├── permissions.ts
│   │   │       ├── config.ts
│   │   │       ├── routes.ts
│   │   │       └── api.ts
│   │   │
│   │   ├── 📁 types/
│   │   │   ├── customer.ts
│   │   │   ├── product.ts
│   │   │   ├── invoice.ts
│   │   │   ├── inventory.ts
│   │   │   ├── user.ts
│   │   │   ├── graphql.ts
│   │   │   └── api.ts
│   │   │
│   │   ├── 📁 styles/
│   │   │   ├── globals.css
│   │   │   ├── tailwind.css
│   │   │   ├── components.css
│   │   │   └── themes/
│   │   │       ├── light.css
│   │   │       └── dark.css
│   │   │
│   │   └── 📁 i18n/
│   │       ├── index.ts
│   │       ├── 📁 locales/
│   │       │   ├── en/
│   │       │   │   ├── common.json
│   │       │   │   ├── customers.json
│   │       │   │   ├── products.json
│   │       │   │   └── dashboard.json
│   │       │   └── ar/
│   │       │       ├── common.json
│   │       │       ├── customers.json
│   │       │       ├── products.json
│   │       │       └── dashboard.json
│   │       └── 📁 components/
│   │           └── LanguageSwitcher.tsx
│   │
│   ├── public/
│   │   ├── images/
│   │   │   ├── logo.svg
│   │   │   ├── favicon.ico
│   │   │   └── og-image.png
│   │   ├── fonts/
│   │   ├── locales/
│   │   └── manifest.json
│   │
│   ├── tests/
│   │   ├── 📁 unit/
│   │   ├── 📁 integration/
│   │   ├── 📁 e2e/
│   │   └── setup.ts
│   │
│   ├── package.json
│   ├── pnpm-lock.yaml
│   ├── tsconfig.json
│   ├── tsconfig.node.json
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── vitest.config.ts
│   ├── playwright.config.ts
│   ├── .eslintrc.js
│   ├── .prettierrc
│   ├── .env.example
│   ├── .env.development
│   ├── .env.production
│   ├── Dockerfile
│   ├── nginx.conf
│   └── README.md
│
├── 📁 mobile/                                          # React Native
│   │
│   ├── 📁 src/
│   │   ├── 📁 screens/
│   │   │   ├── 📁 auth/
│   │   │   │   ├── LoginScreen.tsx
│   │   │   │   ├── RegisterScreen.tsx
│   │   │   │   └── ForgotPasswordScreen.tsx
│   │   │   ├── 📁 main/
│   │   │   │   ├── DashboardScreen.tsx
│   │   │   │   ├── 📁 customers/
│   │   │   │   │   ├── CustomersScreen.tsx
│   │   │   │   │   ├── CustomerDetailScreen.tsx
│   │   │   │   │   └── AddCustomerScreen.tsx
│   │   │   │   ├── 📁 products/
│   │   │   │   │   ├── ProductsScreen.tsx
│   │   │   │   │   ├── ProductDetailScreen.tsx
│   │   │   │   │   └── ScanProductScreen.tsx
│   │   │   │   ├── 📁 orders/
│   │   │   │   │   ├── OrdersScreen.tsx
│   │   │   │   │   ├── OrderDetailScreen.tsx
│   │   │   │   │   └── ProcessOrderScreen.tsx
│   │   │   │   ├── 📁 inventory/
│   │   │   │   │   ├── InventoryScreen.tsx
│   │   │   │   │   └── StockTakeScreen.tsx
│   │   │   │   ├── 📁 attendance/
│   │   │   │   │   ├── AttendanceScreen.tsx
│   │   │   │   │   ├── CheckInScreen.tsx
│   │   │   │   │   └── LeaveRequestScreen.tsx
│   │   │   │   └── ProfileScreen.tsx
│   │   │   └── 📁 shared/
│   │   │       ├── NotificationsScreen.tsx
│   │   │       └── SettingsScreen.tsx
│   │   │
│   │   ├── 📁 components/
│   │   │   ├── 📁 ui/
│   │   │   │   ├── BottomTabBar.tsx
│   │   │   │   ├── Header.tsx
│   │   │   │   ├── SearchBar.tsx
│   │   │   │   ├── LoadingIndicator.tsx
│   │   │   │   ├── EmptyState.tsx
│   │   │   │   ├── ErrorView.tsx
│   │   │   │   └── 📁 cards/
│   │   │   │       ├── OrderCard.tsx
│   │   │   │       ├── CustomerCard.tsx
│   │   │   │       ├── ProductCard.tsx
│   │   │   │       └── StatCard.tsx
│   │   │   ├── 📁 forms/
│   │   │   │   ├── FormInput.tsx
│   │   │   │   ├── FormSelect.tsx
│   │   │   │   └── FormDatePicker.tsx
│   │   │   ├── 📁 scanners/
│   │   │   │   ├── BarcodeScanner.tsx
│   │   │   │   └── QRScanner.tsx
│   │   │   └── 📁 modals/
│   │   │       ├── ConfirmModal.tsx
│   │   │       └── SuccessModal.tsx
│   │   │
│   │   ├── 📁 navigation/
│   │   │   ├── AppNavigator.tsx
│   │   │   ├── AuthNavigator.tsx
│   │   │   ├── MainNavigator.tsx
│   │   │   ├── types.ts
│   │   │   └── 📁 stacks/
│   │   │       ├── CustomersStack.tsx
│   │   │       ├── ProductsStack.tsx
│   │   │       └── OrdersStack.tsx
│   │   │
│   │   ├── 📁 services/
│   │   │   ├── api.ts
│   │   │   ├── graphql.ts
│   │   │   ├── storage.ts
│   │   │   ├── notification.ts
│   │   │   └── 📁 native/
│   │   │       ├── CameraService.ts
│   │   │       ├── LocationService.ts
│   │   │       └── BiometricService.ts
│   │   │
│   │   ├── 📁 store/
│   │   │   ├── authStore.ts
│   │   │   ├── orderStore.ts
│   │   │   ├── notificationStore.ts
│   │   │   └── syncStore.ts                # Offline sync
│   │   │
│   │   ├── 📁 hooks/
│   │   │   ├── useAuth.ts
│   │   │   ├── useCamera.ts
│   │   │   ├── useLocation.ts
│   │   │   ├── useBiometric.ts
│   │   │   ├── useOfflineSync.ts
│   │   │   └── usePushNotifications.ts
│   │   │
│   │   ├── 📁 types/
│   │   │   ├── customer.ts
│   │   │   ├── product.ts
│   │   │   ├── order.ts
│   │   │   └── navigation.ts
│   │   │
│   │   ├── 📁 utils/
│   │   │   ├── formatters.ts
│   │   │   ├── validators.ts
│   │   │   ├── permissions.ts
│   │   │   └── offlineQueue.ts
│   │   │
│   │   └── 📁 constants/
│   │       ├── colors.ts
│   │       ├── config.ts
│   │       └── routes.ts
│   │
│   ├── android/                                      # Generated
│   ├── ios/                                          # Generated
│   ├── Gemfile
│   ├── package.json
│   ├── metro.config.js
│   ├── babel.config.js
│   ├── react-native.config.js
│   ├── .env.example
│   ├── .env.development
│   ├── .env.production
│   ├── fastlane/
│   │   ├── Fastfile
│   │   ├── Appfile
│   │   └── 📁 actions/
│   ├── Dockerfile.build
│   └── README.md
│
├── 📁 infrastructure/
│   │
│   ├── 📁 kubernetes/
│   │   ├── 📁 base/
│   │   │   ├── namespace.yaml
│   │   │   ├── configmap.yaml
│   │   │   └── secrets.yaml
│   │   ├── 📁 services/
│   │   │   ├── auth-service/
│   │   │   │   ├── deployment.yaml
│   │   │   │   ├── service.yaml
│   │   │   │   └── hpa.yaml
│   │   │   ├── customer-service/
│   │   │   ├── product-service/
│   │   │   ├── inventory-service/
│   │   │   ├── invoice-service/
│   │   │   ├── order-service/
│   │   │   ├── notification-service/
│   │   │   ├── report-service/
│   │   │   ├── api-gateway/
│   │   │   └── web-app/
│   │   ├── 📁 databases/
│   │   │   ├── postgres/
│   │   │   │   ├── statefulset.yaml
│   │   │   │   ├── service.yaml
│   │   │   │   └── persistent-volume.yaml
│   │   │   ├── redis/
│   │   │   │   ├── deployment.yaml
│   │   │   │   └── service.yaml
│   │   │   └── elasticsearch/
│   │   │       ├── statefulset.yaml
│   │   │       └── service.yaml
│   │   ├── 📁 ingress/
│   │   │   ├── ingress.yaml
│   │   │   └── certificates.yaml
│   │   ├── 📁 monitoring/
│   │   │   ├── prometheus/
│   │   │   │   ├── prometheus-config.yaml
│   │   │   │   └── service-monitor.yaml
│   │   │   ├── grafana/
│   │   │   │   ├── grafana-config.yaml
│   │   │   │   └── dashboards/
│   │   │   ├── loki/
│   │   │   │   └── loki-config.yaml
│   │   │   └── jaeger/
│   │   │       └── jaeger-config.yaml
│   │   ├── kustomization.yaml
│   │   └── README.md
│   │
│   ├── 📁 terraform/
│   │   ├── 📁 modules/
│   │   │   ├── 📁 vpc/
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   └── outputs.tf
│   │   │   ├── 📁 eks/
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   └── outputs.tf
│   │   │   ├── 📁 rds/
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   └── outputs.tf
│   │   │   └── 📁 s3/
│   │   │       ├── main.tf
│   │   │       ├── variables.tf
│   │   │       └── outputs.tf
│   │   ├── 📁 environments/
│   │   │   ├── 📁 dev/
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   └── terraform.tfvars
│   │   │   ├── 📁 staging/
│   │   │   │   └── ...
│   │   │   └── 📁 prod/
│   │   │       └── ...
│   │   └── backend.tf
│   │
│   ├── 📁 helm/
│   │   ├── 📁 erp-nexus/
│   │   │   ├── Chart.yaml
│   │   │   ├── values.yaml
│   │   │   ├── values-dev.yaml
│   │   │   ├── values-prod.yaml
│   │   │   ├── 📁 templates/
│   │   │   │   ├── _helpers.tpl
│   │   │   │   ├── deployment.yaml
│   │   │   │   ├── service.yaml
│   │   │   │   ├── ingress.yaml
│   │   │   │   ├── configmap.yaml
│   │   │   │   └── hpa.yaml
│   │   │   └── README.md
│   │   └── 📁 charts/
│   │
│   ├── 📁 ansible/                                   # Alternative to Terraform
│   │   ├── playbooks/
│   │   │   ├── setup-server.yml
│   │   │   ├── deploy-backend.yml
│   │   │   └── deploy-web.yml
│   │   └── inventory/
│   │       ├── development
│   │       ├── staging
│   │       └── production
│   │
│   └── 📁 scripts/
│       ├── setup-dev.sh
│       ├── deploy.sh
│       ├── backup-db.sh
│       ├── restore-db.sh
│       ├── seed-data.sh
│       ├── load-test.sh
│       └── security-audit.sh
│
├── 📁 docs/                                            # Documentation
│   │
│   ├── 📁 architecture/
│   │   ├── architecture-overview.md
│   │   ├── system-context-diagram.md
│   │   ├── container-diagram.md
│   │   ├── component-diagram.md
│   │   ├── sequence-diagrams/
│   │   │   ├── login-flow.md
│   │   │   ├── create-invoice-flow.md
│   │   │   └── order-to-payment-flow.md
│   │   ├── adr/                                       # Architecture Decision Records
│   │   │   ├── adr-001-microservices-vs-monolith.md
│   │   │   ├── adr-002-graphql-vs-rest.md
│   │   │   ├── adr-003-rls-for-multi-tenancy.md
│   │   │   └── adr-004-event-driven-architecture.md
│   │   └── c4-model/
│   │       ├── context.puml
│   │       ├── container.puml
│   │       └── component.puml
│   │
│   ├── 📁 api/
│   │   ├── graphql-schema.md
│   │   ├── rest-api.md
│   │   ├── webhooks.md
│   │   └── postman-collection.json
│   │
│   ├── 📁 database/
│   │   ├── erd.md
│   │   ├── schema-diagram.md
│   │   ├── rls-policies.md
│   │   ├── migration-guide.md
│   │   └── backup-strategy.md
│   │
│   ├── 📁 deployment/
│   │   ├── local-development.md
│   │   ├── docker-compose-deployment.md
│   │   ├── kubernetes-deployment.md
│   │   ├── aws-deployment.md
│   │   ├── digital-ocean-deployment.md
│   │   └── troubleshooting.md
│   │
│   ├── 📁 guides/
│   │   ├── getting-started.md
│   │   ├── contribution-guide.md
│   │   ├── code-style-guide.md
│   │   ├── testing-guide.md
│   │   ├── security-guide.md
│   │   └── performance-tuning.md
│   │
│   ├── 📁 academic/                                    # للمقدمة للجامعات
│   │   ├── project-proposal.pdf
│   │   ├── system-architecture-paper.md
│   │   ├── technical-report.pdf
│   │   ├── presentation.pptx
│   │   └── poster.pdf
│   │
│   └── 📁 images/
│       ├── architecture-diagram.png
│       ├── erd-diagram.png
│       ├── ui-screenshots/
│       │   ├── web-dashboard.png
│       │   ├── web-customers.png
│       │   ├── mobile-orders.png
│       │   └── mobile-scan.png
│       └── deployment-diagram.png
│
├── 📁 tests/                                           # End-to-End & Performance Tests
│   ├── 📁 e2e/
│   │   ├── playwright/
│   │   │   ├── login.spec.ts
│   │   │   ├── customers.spec.ts
│   │   │   ├── products.spec.ts
│   │   │   └── invoices.spec.ts
│   │   └── cypress/
│   │       └── ...
│   ├── 📁 performance/
│   │   ├── k6/
│   │   │   ├── load-test.js
│   │   │   ├── stress-test.js
│   │   │   └── spike-test.js
│   │   └── artillery/
│   │       └── ...
│   ├── 📁 security/
│   │   ├── owasp-zap-scan.sh
│   │   ├── snyk-scan.sh
│   │   └── penetration-testing.md
│   └── 📁 contract/
│       └── pact/
│           └── ...
│
├── 📁 tools/
│   ├── 📁 scripts/
│   │   ├── generate-types.sh
│   │   ├── generate-graphql-schema.sh
│   │   └── seed-database.sh
│   ├── 📁 docker/
│   │   ├── dev.Dockerfile
│   │   └── prod.Dockerfile
│   └── 📁 templates/
│       ├── microservice-template/
│       └── component-template/
│
├── .env.example
├── .env.development
├── .env.production
├── .gitignore
├── .gitlab-ci.yml                                    # If using GitLab
├── .pre-commit-config.yaml
├── .eslintrc.js
├── .prettierrc
├── .editorconfig
├── .dockerignore
├── .sonarcloud.properties
├── sonar-project.properties
├── package.json                                      # Root package for monorepo
├── pnpm-workspace.yaml                               # If using pnpm workspaces
├── turbo.json                                        # Turborepo for monorepo
├── nx.json                                           # Nx for monorepo
├── docker-compose.yml                                # Local development
├── docker-compose.prod.yml
├── Makefile
├── LICENSE                                           # MIT or Apache 2.0
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── README.md                                         # Main documentation
└── .github/README.md                                 # For GitHub display
