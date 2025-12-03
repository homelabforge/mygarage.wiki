# Document Management

Store, organize, and search vehicle documents including registration, insurance, owner's manuals, warranties, and receipts.

---

## Why Store Documents in MyGarage?

- **Centralized Storage** - All vehicle documents in one place
- **OCR Text Extraction** - Search document contents by keyword
- **Quick Access** - Find insurance card or registration instantly
- **Digital Backup** - Never lose important documents
- **Share Easily** - Send documents to mechanics, buyers, insurance
- **Expiration Alerts** - Get notified when insurance/registration expires

---

## Uploading Documents

### Quick Upload

1. Go to vehicle detail page
2. Click **"Documents"** tab
3. Click **"Upload Document"** or drag-and-drop
4. Select document type:
   - Registration
   - Insurance
   - Owner's Manual
   - Warranty
   - Receipt
   - Inspection Report
   - Other
5. Choose file (PDF, JPG, PNG, or multi-page TIFF)
6. Click **"Upload"**

MyGarage automatically:
- ✅ Extracts text via OCR (Optical Character Recognition)
- ✅ Generates thumbnail preview
- ✅ Indexes for search
- ✅ Compresses for storage (preserves original quality)

### Detailed Document Upload

For documents requiring metadata:

1. Click **"Upload Document"**
2. Select file
3. Fill in document details:

**Document Information**:
- **Document Type** - Category **(required)**
- **Title** - Custom name (e.g., "2024 State Farm Policy")
- **Description** - Notes about document
- **Issue Date** - When document was issued
- **Expiration Date** - When it expires (triggers reminders)
- **Document Number** - Policy #, VIN, reference number

**Tags**:
- Add tags for organization (e.g., "Active", "Expired", "Archived")

**Privacy**:
- **Sensitive Document** - Requires password to view (optional)

4. Click **"Upload"**

---

## Document Types

### Registration

**What to Upload**:
- Vehicle registration card
- Title (if you own vehicle outright)
- License plate documents

**Useful Fields**:
- **Issue Date** - When registration was issued
- **Expiration Date** - When renewal is due
- **Document Number** - Registration number

**Reminder**: MyGarage alerts you 30 days before registration expires.

### Insurance

**What to Upload**:
- Current insurance card (front and back)
- Full insurance policy (declarations page)
- Proof of insurance letter

**Useful Fields**:
- **Issue Date** - Policy start date
- **Expiration Date** - Policy end date (usually 6 or 12 months)
- **Document Number** - Policy number
- **Description** - Insurer name, coverage limits

**Reminder**: MyGarage alerts you before insurance expires.

### Owner's Manual

**What to Upload**:
- Factory owner's manual (PDF)
- Maintenance schedule booklet
- Quick reference guides

**Use Cases**:
- Look up tire pressure specifications
- Find recommended service intervals
- Locate fuse box diagrams
- Check fluid capacities

**OCR Benefit**: Search for "tire pressure" and find exact page.

### Warranty

**What to Upload**:
- Factory warranty documents
- Extended warranty contracts
- Powertrain warranty info
- Parts warranty receipts

**Useful Fields**:
- **Issue Date** - Warranty start
- **Expiration Date** - Warranty end
- **Document Number** - Warranty contract number
- **Description** - Coverage details (e.g., "Bumper-to-bumper 3yr/36k miles")

**Reminder**: MyGarage alerts you before warranty expires.

### Receipts

**What to Upload**:
- Service receipts (oil changes, repairs)
- Parts purchase receipts
- Fuel receipts (if not tracking via fuel log)
- Toll receipts (for tax deduction)

**Note**: Receipts can also be attached directly to service records for better organization.

### Inspection Reports

**What to Upload**:
- State inspection reports
- Emissions test results
- Pre-purchase inspections
- Insurance appraisals

**Use Cases**:
- Prove vehicle passed inspection
- Track recurring issues noted in inspections
- Document vehicle condition for insurance

### Other Documents

**Examples**:
- Loan/lease documents
- Sales contract (purchase agreement)
- Trade-in appraisal
- Parking permits
- HOA vehicle registration
- Toll transponder documents

---

## OCR Text Extraction

MyGarage uses **Tesseract OCR** and **PyMuPDF** to extract text from uploaded documents.

### How OCR Works

1. Upload document (PDF, image, or scan)
2. MyGarage processes each page:
   - Converts to image (if PDF)
   - Analyzes text regions
   - Extracts characters using machine learning
   - Indexes text for search
3. Text is stored alongside document

### Searchable Documents

Once OCR completes, you can:
- **Search by keyword** - Find "policy number" across all documents
- **Copy text** - Copy VIN, policy numbers, part numbers
- **Highlight results** - Search highlights matches

### OCR Accuracy

**High Accuracy** (>95%):
- ✅ Typed documents (insurance policies, manuals)
- ✅ High-resolution scans (300+ DPI)
- ✅ Clean, well-lit photos

**Medium Accuracy** (70-95%):
- ⚠️ Handwritten notes (some characters misread)
- ⚠️ Low-resolution photos (<200 DPI)
- ⚠️ Faded receipts (thermal paper)

**Low Accuracy** (<70%):
- ❌ Blurry photos
- ❌ Crumpled or damaged documents
- ❌ Poor lighting (shadows, glare)

**Tips for Better OCR**:
- Use flat, well-lit surface
- Take photo perpendicular to document (not at angle)
- Use scanner if available (300 DPI recommended)
- Avoid shadows and glare

---

## Organizing Documents

### Folders (Virtual)

Organize documents into folders:
- **Active** - Current registration, insurance, warranty
- **Expired** - Old insurance policies, expired registrations
- **Receipts** - All service receipts
- **Manuals** - Owner's manuals, technical docs

**How to Create Folders**:
1. Go to **"Documents"** tab
2. Click **"New Folder"**
3. Name folder (e.g., "2024 Documents")
4. Drag documents into folder

### Tags

Add tags to documents for flexible organization:
- **Active** - Currently valid documents
- **Expired** - No longer active
- **Tax Deduction** - Business vehicle expenses
- **Warranty** - Covered under warranty
- **Important** - High-priority documents

**How to Tag Documents**:
1. Select document(s)
2. Click **"Add Tag"**
3. Choose existing tag or create new
4. Tagged documents appear in filtered views

### Sorting Documents

Sort documents by:
- **Upload Date** - Most recent first
- **Expiration Date** - Soonest expiring first
- **Document Type** - Group by category
- **Alphabetical** - By title
- **File Size** - Largest first

---

## Searching Documents

### Quick Search

Use the search bar to find documents:
- **By title** - Search document names
- **By text content** - Search OCR-extracted text
- **By document type** - "registration", "insurance"
- **By tags** - Search tagged documents

**Examples**:
- `policy number` - Finds all documents containing "policy number"
- `tire pressure` - Finds owner's manual page with specs
- `receipt 2024` - Finds all receipts from 2024

### Advanced Search

1. Click **"Advanced Search"**
2. Filter by:
   - **Document Type** - Select one or more types
   - **Date Range** - Upload date or expiration date
   - **Tags** - Filter by tags
   - **File Type** - PDF, JPG, PNG
   - **Text Content** - Keyword search in OCR text
3. Click **"Search"**

---

## Document Reminders

Get notified before documents expire:

### Expiration Reminders

1. Upload document with expiration date (e.g., insurance)
2. MyGarage automatically creates reminder
3. Receive alerts:
   - **30 days before** - "Insurance expires in 30 days"
   - **7 days before** - "Insurance expires in 7 days"
   - **On expiration date** - "Insurance expired today"
   - **After expiration** - "Insurance expired 10 days ago"

### Reminder Notification Methods

Configure in **Settings → Notifications**:
- ✅ **Dashboard banner** - Red alert on dashboard
- ✅ **Email notifications** - Sent to your email
- ✅ **Push notifications** - Mobile app (if available)

### Renewing Documents

When you renew a document:
1. Upload new document (e.g., new insurance policy)
2. Mark old document as "Replaced by [new document]"
3. Old document moved to "Expired" folder
4. Reminder updates with new expiration date

---

## Sharing Documents

Share documents with mechanics, insurance, or buyers:

### Share Link

1. Select document
2. Click **"Share"**
3. Choose sharing method:
   - **Public Link** - Anyone with link can view (no login)
   - **Password-Protected Link** - Require password to view
   - **Expiring Link** - Link expires after X days
4. Copy link or download QR code
5. Share with recipient

**Use Cases**:
- Send insurance card to body shop
- Share registration with DMV
- Provide owner's manual to mechanic

### Download & Email

1. Select document
2. Click **"Download"**
3. Original file downloads (not screenshot)
4. Email to recipient

### Print

1. Select document
2. Click **"Print"**
3. Browser print dialog opens
4. Print to physical printer or save as PDF

---

## Document Version History

Track changes to documents:

### Automatic Versioning

When you upload a new version of a document:
1. MyGarage detects same document type
2. Asks: "Replace existing document or keep both?"
3. If **"Replace"**:
   - Old version moved to "Version History"
   - New version becomes primary
   - Old version accessible via **"View History"** button

**Example**:
- Upload 2024 insurance policy
- Upload 2025 insurance policy (replaces 2024)
- 2024 policy accessible via "Version History"

### Viewing Version History

1. Click document
2. Click **"Version History"**
3. See all previous versions with dates
4. Click version to view or download
5. Optionally restore old version as primary

---

## Bulk Operations

Perform actions on multiple documents:

### Bulk Download

1. Select multiple documents (checkboxes)
2. Click **"Download Selected"**
3. Documents packaged as ZIP file
4. Download ZIP archive

### Bulk Delete

1. Select multiple documents
2. Click **"Delete Selected"**
3. Confirm deletion
4. **WARNING**: Deletion is permanent!

### Bulk Tag

1. Select multiple documents
2. Click **"Add Tag"**
3. Choose or create tag
4. All selected documents tagged

### Bulk Move

1. Select multiple documents
2. Click **"Move to Folder"**
3. Choose destination folder
4. Documents moved

---

## Document Storage

### File Size Limits

- **Photos (JPG, PNG)**: 10MB per file
- **Documents (PDF)**: 25MB per file
- **Multi-page PDFs**: 50MB per file

**Recommendation**: Compress large PDFs before uploading using tools like Adobe Acrobat or online compressors.

### Storage Quota

- **Default**: Unlimited (self-hosted)
- **Database**: SQLite or PostgreSQL (configurable)
- **File Storage**: `/data/documents/` directory

**Disk Space Monitoring**:
- Go to **Settings → Storage**
- View total document storage used
- Identify largest documents
- Archive or delete old documents if needed

---

## Importing Documents

Import documents from other sources:

### From Email

1. Download attachment from email
2. Upload to MyGarage via **"Upload Document"**

### From Cloud Storage

1. Download from Google Drive, Dropbox, OneDrive
2. Upload to MyGarage

### From Scanner

1. Scan document at 300 DPI or higher
2. Save as PDF or JPG
3. Upload to MyGarage

### Bulk Import

1. Organize documents in folder on computer
2. Go to **Settings → Import Documents**
3. Select folder
4. Choose document type (or auto-detect)
5. Click **"Import"**
6. MyGarage uploads and processes all files

---

## Exporting Documents

Export documents for backup or migration:

### Export All Documents

1. Go to **Settings → Export Data**
2. Select **"Documents"**
3. Choose format:
   - **ZIP Archive** - All original files in folders
   - **JSON** - Metadata + file references
   - **PDF Report** - Combined PDF with all documents
4. Click **"Export"**
5. Download archive

### Export by Vehicle

1. Go to vehicle detail page → **"Documents"** tab
2. Click **"Export All"**
3. Downloads ZIP file with all vehicle documents

**Use Cases**:
- Backup before major update
- Transfer documents to new owner
- Migrate to another system
- Legal/tax documentation

---

## Document Security

### Password-Protected Documents

Require password to view sensitive documents:

1. Upload document
2. Check **"Password Protect"**
3. Set password
4. Click **"Save"**

**When viewing**:
- User must enter password
- Password not stored in plain text (hashed)
- Failed attempts logged

**Use Cases**:
- Social Security Number (title documents)
- Loan documents with account numbers
- Personal information

### Access Control (Multi-User Mode)

If using **local** or **OIDC** authentication:

- **Admin users** - Can view all documents
- **Standard users** - Can view only their vehicles' documents
- **Shared vehicles** - All assigned users can view documents

---

## Document Best Practices

### Upload Critical Documents First

Priority documents:
1. ✅ Current registration
2. ✅ Current insurance policy
3. ✅ Owner's manual
4. ✅ Active warranty documents

### Set Expiration Dates

Always set expiration dates for:
- Registration (annual or biennial)
- Insurance (6 or 12 months)
- Inspections (annual)
- Warranties (varies)

### Organize with Tags

Use consistent tags:
- **Active** - Currently valid
- **Expired** - No longer valid
- **Archived** - Old but kept for records

### Use High-Quality Scans

- ✅ 300 DPI or higher
- ✅ Color scans (preserve highlights, stamps)
- ✅ PDF format (better than JPG for multi-page)

### Regular Backups

Export documents quarterly:
- **Settings → Export Data → Documents**
- Store backup on external drive or cloud storage

---

## Troubleshooting

### OCR Not Extracting Text

**Possible Causes**:
- Low-resolution image (<200 DPI)
- Handwritten document (OCR trained on typed text)
- Document in non-English language

**Solutions**:
- Re-scan at higher DPI (300+)
- Use typed documents when possible
- Manually enter critical info in document description

### Document Won't Upload

**Possible Causes**:
- File too large (>25MB for PDFs)
- Unsupported file type
- Browser timeout (large files on slow connection)

**Solutions**:
- Compress PDF before uploading
- Convert unsupported formats (e.g., .docx → PDF)
- Use wired connection for large uploads

### Expiration Reminders Not Working

**Possible Causes**:
- No expiration date set on document
- Email notifications disabled in settings
- Email address not configured

**Solutions**:
- Edit document, set expiration date
- **Settings → Notifications** - Enable email alerts
- **Settings → Email** - Configure SMTP settings

---

## Need Help?

- **OCR Issues** - See [Troubleshooting Guide](Troubleshooting.md#ocr-problems)
- **Upload Problems** - See [Troubleshooting Guide](Troubleshooting.md#file-upload-issues)
- **FAQ** - Common questions at [FAQ](FAQ.md)
- **Community** - [GitHub Discussions](https://github.com/homelabforge/mygarage/discussions)

---

**Next**: Configure [Authentication](Authentication.md) or learn about [Database Configuration](Database-Configuration.md).
