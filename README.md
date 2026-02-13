# How to Add Your UCAM Certificate to GitHub

## Option A: Add to a Dedicated Credentials Repository (Recommended)

### Step 1: Create a new repository
1. Go to **github.com** → Click **"+"** → **"New repository"**
2. **Name:** `credentials`
3. **Description:** `Academic certificates and credentials`
4. **Public** ✅
5. Check **"Add a README file"**
6. Click **"Create repository"**

### Step 2: Upload the certificate
1. Open the `credentials` repository
2. Click **"Add file"** → **"Upload files"**
3. Drag and drop your `MSc_Bioinformatics_Cert_Diploma_formacion_continua.pdf`
4. Add commit message: `Add UCAM MSc Bioinformatics & Biostatistics certificate`
5. Click **"Commit changes"**

### Step 3: Update the README
Edit the README.md in the `credentials` repo and replace the content with:

```markdown
# Academic Credentials — Farid Hakimi

## Master's Degree in Bioinformatics and Biostatistics
- **Institution:** Universidad Católica San Antonio (UCAM) / CEMP
- **Completed:** October 2025
- **Grade:** 9.43/10 (Excellent)
- **Credits:** 60 ECTS
- **Registration No.:** P59871
- **Certificate:** [View PDF](./MSc_Bioinformatics_Cert_Diploma_formacion_continua.pdf)

### Curriculum
| Module | ECTS |
|--------|------|
| Biochemistry and Molecular Biology | 15 |
| Biostatistics and R | 15 |
| Python | 10 |
| Introduction to Omics Databases and Data Analysis | 10 |
| Final Master's Thesis | 10 |

## MSc Biomedical Science (Medical Microbiology)
- **Institution:** Middlesex University, London
- **Completed:** 2013
- **Grade:** Merit

## BSc (Hons) Biological Science
- **Institution:** Middlesex University, London
- **Completed:** 2011
- **Grade:** Upper Second Class (2:1)
```

---

## Option B: Add to Your Profile README

If you'd rather not create a separate repo, add a link from your `farid-bioinfo` profile README:

1. Go to your `farid-bioinfo` repository
2. Edit `README.md`
3. Under the Education table, add:

```markdown
📄 [View MSc Certificate (PDF)](https://github.com/farid-bioinfo/credentials/blob/main/MSc_Bioinformatics_Cert_Diploma_formacion_continua.pdf)
```

---

## Update Your Profile README

After adding the certificate, update your `farid-bioinfo/README.md` with the new version provided (GitHub_Profile_README.md file). This includes your updated education details matching the UCAM certificate.
