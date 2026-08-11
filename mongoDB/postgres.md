# Add constrant in enum field
```
ALTER TYPE payment_status ADD VALUE 'PARTIALLY_PAID';
ALTER TYPE payment_status ADD VALUE 'PENDING';
ALTER TYPE transaction_status ADD VALUE 'ON_HOLD';
```
# check constrant in table
```
SELECT conname, pg_get_constraintdef(oid)
FROM pg_constraint
WHERE conrelid = 'pos_transactions'::regclass;
```
# delete constrant
```
ALTER TABLE pos_transactions
DROP CONSTRAINT pos_transactions_payment_status_check;
```
# Add constrant all in one
```
ALTER TABLE pos_transactions
ADD CONSTRAINT pos_transactions_payment_status_check
CHECK (
    payment_status IN (
        'PENDING',
        'PROCESSING',
        'PAID',
        'FAILED',
        'REFUNDED',
        'CANCELLED',
        'PENDING_PAYMENT'
    )
);
```
