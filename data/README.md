# Sample data

- `invoices.csv`: eight fictional invoices for the invoice agent demo. Import it into an n8n data table named `Invoices`
  (see the main README). Expected decisions: INV-1001, INV-1003 and INV-1006 approve; INV-1002 and INV-1008 escalate
  (above £10,000); INV-1004 (more than 5% over its purchase order), INV-1005 (vendor not approved) and INV-1007
  (no purchase order) reject.
- The insurance PDFs for the RAG and router demos are generated sample guides for a fictional insurer. They are created
  by the **Sample insurance PDFs** Code node inside the RAG and router workflows, so they ship with the workflow JSON.
