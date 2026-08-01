# PHCheckWriter

A Philippine bank check writer desktop application that prints filled check details (payee, amount in words, date, memo) 
directly onto physical check paper using pre-configured bank profiles.

---

## Features

- Converts numeric amounts to Philippine peso words (e.g. `1500.00` → `One Thousand Five Hundred Pesos Only`)
- Supports multiple bank check layouts via `bank_profiles.json`
- Prints directly onto physical check paper with precise field positioning
- Logs every issued check to `check_register.csv` for record keeping
- Includes a ready-to-run `.exe` for Windows — no Python required for end users

---

## Project Structure

```
PHCheckWriter/
├── checks/                  # Folder where generated check PDFs are saved
├── CheckWriterApp.exe        # Standalone Windows executable (no Python needed)
├── bank_profiles.json        # Bank check layout configurations (field positions)
├── check_register.csv        # Auto-generated log of all issued checks
└── README.md
```

---

## Requirements

### Option A — Run the Executable (Recommended for End Users)

- Windows 10 or Windows 11
- No Python installation required
- All required files must be in the **same folder** as `CheckWriterApp.exe`

### Option B — Run from Source (For Developers)

- Python 3.7 or higher
- pip (Python package manager)

---

## Installation (Run from Source)

**1. Clone the repository**

```bash
git clone https://github.com/eyyVince/PHCheckWriter.git
cd PHCheckWriter
```

**2. Install dependencies**

```bash
pip install reportlab
```

> ReportLab is used for generating and positioning text on check PDFs for printing.

**3. Run the application**

```bash
python CheckWriterApp.py
```

---

## Installation (Run the Executable)

1. Download or clone this repository
2. Make sure the following files are in the **same folder**:
   - `CheckWriterApp.exe`
   - `bank_profiles.json`
   - `check_register.csv` (auto-created on first run if missing)
   - `checks/` folder (auto-created on first run if missing)
3. Double-click `CheckWriterApp.exe` to launch

---

## How to Use

1. Launch `CheckWriterApp.exe` or run `python CheckWriterApp.py`
2. Select your **bank profile** from the dropdown (based on your check's layout)
3. Fill in the following fields:
   - **Date** — date to print on the check
   - **Payee** — name of the person or company to pay
   - **Amount** — numeric amount (e.g. `5000.00`)
   - **Memo** — optional note or reference
4. Click **Print Check** — the app will:
   - Generate a PDF with the filled check details
   - Save it to the `checks/` folder
   - Log the transaction in `check_register.csv`
5. Open the generated PDF and print it onto your physical check paper

---

## Configuring Bank Profiles

The `bank_profiles.json` file controls where each field is printed on the check based on your bank's check layout. Each profile defines field coordinates in inches.

**Example entry:**

```json
{
  "Generic (calibrate me)": {
    "page_width_in": 8.0,
    "page_height_in": 3.5,
    "date":               { "x": 6.3, "y": 0.45, "font_size": 10 },
    "payee":              { "x": 0.9, "y": 1.05, "font_size": 11 },
    "amount_numeric":     { "x": 6.9, "y": 1.05, "font_size": 11 },
    "amount_words_line1": { "x": 0.6, "y": 1.40, "font_size": 10, "max_chars": 78 },
    "amount_words_line2": { "x": 0.6, "y": 1.65, "font_size": 10, "max_chars": 78 },
    "memo":               { "x": 0.6, "y": 2.85, "font_size": 9  }
  }
}
```

**To add your own bank:**

1. Open `bank_profiles.json` in any text editor
2. Duplicate the `Generic` block and rename it (e.g. `"BDO Unibank"`)
3. Adjust the `x`, `y`, and `font_size` values by doing a test print on plain paper and holding it against your check
4. Save and relaunch the app — your new profile will appear in the dropdown

---

## Check Register

Every successful check print is automatically logged in `check_register.csv` with the following columns:

| Column | Description |
|---|---|
| Date | Date written on the check |
| Payee | Name of the payee |
| Amount | Numeric amount |
| Amount in Words | Full amount in Philippine peso words |
| Memo | Memo/reference note |
| Timestamp | Date and time the check was printed |

---

## Troubleshooting

**App won't open (exe)**
- Make sure `bank_profiles.json` is in the same folder as the `.exe`
- Try right-clicking and selecting "Run as Administrator"

**Fields are misaligned on the check**
- Use the `Generic` profile as a starting point and calibrate `x` and `y` values in `bank_profiles.json`
- Print on plain white paper first and hold it against the check to compare positions

**`checks/` folder not found**
- The folder is created automatically on first run — if it's missing, create it manually in the same directory as the `.exe`

---

## Tech Stack

- **Python 3.7+**
- **ReportLab** — PDF generation and text positioning
- **Tkinter** — Desktop GUI (built into Python standard library)
- **JSON** — Bank profile configuration
- **CSV** — Check register logging

---

## Author

**Vincent Bernaldo**
- GitHub: [@eyyVince](https://github.com/eyyVince)
- Portfolio: [webportfolio-amber-theta.vercel.app](https://webportfolio-amber-theta.vercel.app)
