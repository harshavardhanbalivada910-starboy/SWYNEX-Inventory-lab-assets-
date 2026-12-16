# SWYNEX-Inventory-lab-assets-TASK 01: INVENTORY LAB ASSETS - REPORT

1. TOOLS USED
- MacBook Air M2 (macOS)
- Apple TextEdit (Plain Text mode for CSV inspection and creation)

2. WORKFLOW (ORIGINAL-TO-OUTPUT)
- Copied practice-data.csv to a working file to preserve original data.
- Grouped the 24 synthetic event records by the 'asset' field (LAB-01, LAB-02, LAB-03).
- Aggregated associated services, total event counts, and highest severity per asset into asset-register.csv.
- Executed 3 validation test cases and recorded results in validation-results.csv.

3. ASSUMPTIONS
- All records in practice-data.csv represent fictional practice data.
- Because the input CSV does not include an 'owner' field, owners were explicitly recorded as "Not supplied (Synthetic)" rather than guessed or fabricated.

4. LIMITATIONS
- Source data only logs security/service events (event_id, asset, service, severity, event_type, decision) and lacks hardware specifications, IP addresses, or assigned personnel.
-
