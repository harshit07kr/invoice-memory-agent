# AI Agent: Learned Memory for Invoices

## Overview
This project implements a "Learned Memory" agent that improves invoice processing accuracy over time. Instead of hardcoded rules, the system learns from human corrections to handle vendor-specific patterns (e.g., missing dates, tax logic, SKU mapping).

## Architecture
The system follows a 4-step loop for every invoice:

1.  **Recall:** Fetches vendor-specific memory (if exists) from `memory_store.json`.
2.  **Apply:** Uses learned rules to:
    * Extract missing fields (regex anchors).
    * Map descriptions to standardized SKUs.
    * Adjust tax calculations (e.g., VAT inclusive logic).
3.  **Decide:** Calculates confidence and flags low-confidence results for human review.
4.  **Learn:** Analyzes human corrections to generate new rules (e.g., "When human fixes `serviceDate`, look at the word preceding the value in `rawText`").

## Technical Design
* **Language:** TypeScript (Node.js)
* **Persistence:** File-based JSON (`memory_store.json`).
* **Key Logic:**
    * **Heuristic Learning:** The `MemoryManager` identifies patterns by comparing the "Corrected Value" against the "Raw Text" to find anchors (e.g., "Leistungsdatum").
    * **Feedback Loop:** Every correction creates a permanent rule that improves future processing for that vendor.

## How to Run
1.  **Install Dependencies:**
    ```bash
    npm install
    ```
2.  **Run the Demo:**
    ```bash
    npx ts-node agent.ts
    ```

## Demo Scenarios
The `agent.ts` script runs three scenarios based on the assignment data:
1.  **Supplier GmbH:** Learns to extract `serviceDate` using the anchor "Leistungsdatum".
2.  **Parts AG:** Learns to recalculate tax backwards from Gross Total when "Prices incl. VAT" is detected.
3.  **Freight & Co:** Learns to map the description "Seefracht / Shipping" to the SKU "FREIGHT".