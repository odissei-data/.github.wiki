# Deployments

This page documents every current (23-03-2026) Prefect deployment in the ingestion-workflow-orchestrator and the services each one calls.

All ingestion deployments write to **portal.odissei.nl** (production). Source URLs and OAI sets are defined in `scripts/configuration/odissei_settings.toml`.

---

## Ingestion Deployments

### AVANS

- **Source:** https://dataverse.nl - OAI set `Avans_Social_Sciences`
- **Dataverse alias:** `AvansHogeschool`

**Pipeline:**

1. OAI-PMH Harvester
2. Dataverse Metadata Fetcher
3. Dataverse Mapper
4. Metadata Refiner (`/metadata-refinement/datastation`)
5. Metadata Enhancer (ELSST/en)
6. Dataverse Import

---

### CBS

- **Source:** S3/MinIO bucket - no OAI harvesting
- **Dataverse alias:** `cbs`

**Pipeline:**

1. Email Sanitizer
2. DANS Transformer (XML → JSON)
3. Dataverse Mapper
4. Metadata Refiner (`/metadata-refinement/cbs`)
5. Metadata Enhancer - variable
6. Metadata Enhancer - ELSST/nl
7. Metadata Enhancer - CBS-taxonomy
8. Metadata Enhancer - CBS-vocab
9. Metadata Enhancer - frequency
10. DOI Minter _(production only, guarded by `MINT_DOIS=true`)_
11. Dataverse Import

---

### CID

- **Source:** https://data.individualdevelopment.nl - OAI-PMH
- **Dataverse alias:** `cid`

**Pipeline:**

1. OAI-PMH Harvester
2. DANS Transformer (XML → Dataverse JSON via XSLT `cid-oaipmh-to-dv-v1.xsl`)
3. Dataverse Import

---

### DANS

- **Source:** https://ssh.datastations.nl - OAI set `social_sciences`
- **Dataverse alias:** `dans`

**Pipeline:**

1. OAI-PMH Harvester
2. Dataverse Metadata Fetcher
3. Dataverse Mapper
4. Metadata Refiner (`/metadata-refinement/datastation`)
5. Metadata Enhancer (ELSST/en)
6. Dataverse Import

---

### DELFT

- **Source:** https://dataverse.nl - OAI set `TUDelft_Social_Sciences`
- **Dataverse alias:** `delft`

**Pipeline:**

1. OAI-PMH Harvester
2. Dataverse Metadata Fetcher
3. Dataverse Mapper
4. Metadata Refiner (`/metadata-refinement/datastation`)
5. Metadata Enhancer (ELSST/en)
6. Dataverse Import

---

### DVNL_ODISSEI

- **Source:** https://dataverse.nl - OAI set `ODISSEI_Social_Sciences`
- **Dataverse alias:** `odissei`

**Pipeline:**

1. OAI-PMH Harvester
2. Dataverse Metadata Fetcher
3. Dataverse Mapper
4. Metadata Refiner (`/metadata-refinement/datastation`)
5. Metadata Enhancer (ELSST/en)
6. Dataverse Import

---

### FONTYS

- **Source:** https://dataverse.nl - OAI set `Fontys_social_sciences`
- **Dataverse alias:** `fontys`

**Pipeline:**

1. OAI-PMH Harvester
2. Dataverse Metadata Fetcher
3. Dataverse Mapper
4. Metadata Refiner (`/metadata-refinement/datastation`)
5. Metadata Enhancer (ELSST/en)
6. Dataverse Import

---

### GRONINGEN

- **Source:** https://dataverse.nl - OAI set `Groningen_Social_Sciences`
- **Dataverse alias:** `groningen`

**Pipeline:**

1. OAI-PMH Harvester
2. Dataverse Metadata Fetcher
3. Dataverse Mapper
4. Metadata Refiner (`/metadata-refinement/datastation`)
5. Metadata Enhancer (ELSST/en)
6. Dataverse Import

---

### HANZE

- **Source:** https://dataverse.nl - OAI set `Hanze_Social_Sciences`
- **Dataverse alias:** `hanze`

**Pipeline:**

1. OAI-PMH Harvester
2. Dataverse Metadata Fetcher
3. Dataverse Mapper
4. Metadata Refiner (`/metadata-refinement/datastation`)
5. Metadata Enhancer (ELSST/en)
6. Dataverse Import

---

### HR

- **Source:** https://dataverse.nl - OAI set `HR_Social_Sciences`
- **Dataverse alias:** `hr`

**Pipeline:**

1. OAI-PMH Harvester
2. Dataverse Metadata Fetcher
3. Dataverse Mapper
4. Metadata Refiner (`/metadata-refinement/datastation`)
5. Metadata Enhancer (ELSST/en)
6. Dataverse Import

---

### LEIDEN

- **Source:** https://dataverse.nl - OAI set `Leiden_Social_Sciences`
- **Dataverse alias:** `leidenuniversity`

**Pipeline:**

1. OAI-PMH Harvester
2. Dataverse Metadata Fetcher
3. Dataverse Mapper
4. Metadata Refiner (`/metadata-refinement/datastation`)
5. Metadata Enhancer (ELSST/en)
6. Dataverse Import

---

### LISS

- **Source:** S3/MinIO bucket - LISS-specific harvest protocol
- **Dataverse alias:** `liss`

**Pipeline:**

1. OAI Harvester (LISS-specific protocol)
2. Dataverse Mapper
3. Metadata Refiner (`/metadata-refinement/liss`)
4. Metadata Enhancer (ELSST/en)
5. Dataverse Import

---

### MAASTRICHT

- **Source:** https://dataverse.nl - OAI set `Maastricht_Social_Sciences`
- **Dataverse alias:** `maastricht`

**Pipeline:**

1. OAI-PMH Harvester
2. Dataverse Metadata Fetcher
3. Dataverse Mapper
4. Metadata Refiner (`/metadata-refinement/datastation`)
5. Metadata Enhancer (ELSST/en)
6. Dataverse Import

---

### TILBURG

- **Source:** https://dataverse.nl - OAI set `Tilburg_Social_Sciences`
- **Dataverse alias:** `tiu`

**Pipeline:**

1. OAI-PMH Harvester
2. Dataverse Metadata Fetcher
3. Dataverse Mapper
4. Metadata Refiner (`/metadata-refinement/datastation`)
5. Metadata Enhancer (ELSST/en)
6. Dataverse Import

---

### UMCU

- **Source:** https://dataverse.nl - OAI set `UMCU_Social_Sciences`
- **Dataverse alias:** `UMCU`

**Pipeline:**

1. OAI-PMH Harvester
2. Dataverse Metadata Fetcher
3. Dataverse Mapper
4. Metadata Refiner (`/metadata-refinement/datastation`)
5. Metadata Enhancer (ELSST/en)
6. Dataverse Import

---

### UTRECHT

- **Source:** https://dataverse.nl - OAI set `UU_Social_Sciences`
- **Dataverse alias:** `UU`

**Pipeline:**

1. OAI-PMH Harvester
2. Dataverse Metadata Fetcher
3. Dataverse Mapper
4. Metadata Refiner (`/metadata-refinement/datastation`)
5. Metadata Enhancer (ELSST/en)
6. Dataverse Import

---

### VU

- **Source:** https://dataverse.nl - OAI set `VU_Social_Sciences`
- **Dataverse alias:** `vuamsterdam`

**Pipeline:**

1. OAI-PMH Harvester
2. Dataverse Metadata Fetcher
3. Dataverse Mapper
4. Metadata Refiner (`/metadata-refinement/datastation`)
5. Metadata Enhancer (ELSST/en)
6. Dataverse Import

---

## Deletion Deployments

Deletion deployments harvest deaccessioned PIDs from the source Dataverse via OAI-PMH (`ListIdentifiers`) and delete the corresponding datasets from portal.odissei.nl.

**Pipeline (all deletion deployments):**

1. OAI-PMH Harvester
2. Dataverse Delete

| Deployment          | Settings   | Source                      |
| ------------------- | ---------- | --------------------------- |
| avans-deletion      | AVANS      | https://dataverse.nl        |
| dans-deletion       | DANS       | https://ssh.datastations.nl |
| fontys-deletion     | FONTYS     | https://dataverse.nl        |
| groningen-deletion  | GRONINGEN  | https://dataverse.nl        |
| hanze-deletion      | HANZE      | https://dataverse.nl        |
| hr-deletion         | HR         | https://dataverse.nl        |
| leiden-deletion     | LEIDEN     | https://dataverse.nl        |
| maastricht-deletion | MAASTRICHT | https://dataverse.nl        |
| tilburg-deletion    | TILBURG    | https://dataverse.nl        |
| trimbos-deletion    | TRIMBOS    | https://dataverse.nl        |
| umcu-deletion       | UMCU       | https://dataverse.nl        |
| utrecht-deletion    | UTRECHT    | https://dataverse.nl        |
| vu-deletion         | VU         | https://dataverse.nl        |
