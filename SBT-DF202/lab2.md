# Controlled USB Evidence Acquisition, Hashing, and Validation

| Student Name | Basiru Aliyu |
|---|---|
| Registration Number | FWSD25/11424 |
| Lab Title | USB Image Acquisition and Hash Verification |
| Course / Module | SBT-DF202 |
| Date Performed | 28/08/2026 |
| Acquisition Method Used | FTK Imager (Windows) |

# 1 Introduction and Objectives

This report documents a controlled forensic acquisition of a personal/instructor-approved test USB flash drive, performed as a digital forensics training exercise. The exercise covers preparation of known evidence on the USB, forensic imaging of the device using an approved tool (FTK Imager or dd/dcfldd), cryptographic hash calculation and comparison to verify acquisition integrity, and validation that the expected evidence file is present and recoverable within the acquired image.

The objective is to demonstrate the standard forensic acquisition workflow: correctly identifying the source device, creating a bit-for-bit image using a write-safe or verified method, proving through hashing that the image is an exact, unaltered copy of the source, and confirming the image's usability by locating known content inside it.

## 1.1 Risks of Low-Level Imaging Tools

Tools such as dd operate directly on block devices with no built-in safety prompts: they will overwrite whatever device or file is specified as the output ('of=') target, including a system disk, if the wrong device identifier is used. FTK Imager reduces this risk somewhat through its device-selection interface but still requires careful verification of the selected source before proceeding.

# 2 Part A: Preparing the USB Evidence

Known, verifiable content was placed on the test USB before acquisition so that its presence in the final image can later be used to prove the acquisition and any subsequent recovery process are complete and accurate.

Create a folder on the test USB named: CIP-B102-Lab4-Evidence

![Evidence screenshot](images/image1.png)

Inside the folder, create: Basiru_Aliyu.txt

![Evidence screenshot](images/image2.png)

Adding some content to the file.

![Evidence screenshot](images/image3.png)

An  image and one PDF file were added to provide additional file types for validation.

![Evidence screenshot](images/image4.png)

# 3 Part B: Evidence Documentation (Pre-Acquisition)

Recording this information before acquisition begins establishes a clear, auditable record of what was done, by whom, and how a core requirement of forensic soundness and chain of custody.

| Case/Lab ID | CIP-B102-Lab4 |
|---|---|
| Student name | Basiru Aliyu |
| USB brand/description | SanDisk 8GB |
| USB capacity | 8 GB / 7.48 GiB actual |
| Date and time prepared | 28/08/2026 |
| Acquisition method | FTK Imager |
| Tool and version | FTK Imager 8.3.0.27 |
| Image filename | CIPB102_Lab4_Basiru_Aliyu_USB.dd |
| Image storage location | C:\Users\BA\Documents |
| Hash algorithm(s) used | MD5 and SHA-1 |

# 4 Part C: Acquiring the USB Image

This section documents the acquisition method actually used. Complete the subsection matching your chosen platform; delete or mark 'Not applicable' for the method not used.

## 4.1 Option A:  Windows using FTK Imager

### 4.1.1 Device Selection and Image Creation

FTK Imager creates a forensic image of a selected physical or logical device without writing to the source in normal operation and can compute a verification hash automatically as part of the imaging process.

Option A - Windows using FTK Imager

Use FTK Imager to create a forensic image of the USB. Carefully verify the selected device, use Raw/DD where applicable, record evidence information, save the image to your computer rather than the source USB, and enable verification after imaging.

![Evidence screenshot](images/image5.png)

Create disk was selected

![Evidence screenshot](images/image6.png)

Physical drive was selected.

![Evidence screenshot](images/image7.png)

the source drive was selected, which is the USB.

![Evidence screenshot](images/image8.png)

![Evidence screenshot](images/image9.png)

Hashes Verify results.

![Evidence screenshot](images/image10.png)

![Evidence screenshot](images/image11.png)

## 4.2 Acquisition Summary

| Method actually used | FTK Imager |
|---|---|
| Source device confirmed as | [Device path or drive description] |
| Image file produced | [Filename and full path] |
| Image file size | [Bytes — should match/relate to source capacity] |
| Acquisition duration | 07:00 minutes |
| Errors during acquisition | None |

# 5 Part D: Hash Verification

Hashing the source device and the acquired image and comparing the results is the primary method of proving that the image is a complete and unaltered copy of the original evidence. A match in both MD5 and SHA-1 provides strong assurance of integrity; SHA-1 is included alongside MD5 because MD5 alone is no longer considered collision-resistant for high-assurance work, though it remains common in forensic tooling for legacy compatibility.

## 5.1 Hashing the Source USB

The following hash was getting from FTK imager.

**MD5 hash**

![Evidence screenshot](images/image10.png)

**SHA-1 hash**

![Evidence screenshot](images/image11.png)

## 5.2 Hashing the Acquired Image using windows CMD

**MD5**

![Evidence screenshot](images/image12.png)

**SHA-1**

![Evidence screenshot](images/image13.png)

| Item | MD5 | SHA-1 |
|---|---|---|
| Source USB | fe9f4c1ee541a7162c6248e6913b3187 | dec60e4e5c8d3e382acc3816c8fa1399a730885e |
| Acquired Image | fe9f4c1ee541a7162c6248e6913b3187 | dec60e4e5c8d3e382acc3816c8fa1399a730885e |
| Match? | Yes | Yes |

## 5.3 Hash Comparison

# 6 Part E: Validating the Acquired Image

Validation confirms the acquired image is not just byte-identical to the source in theory (per the hash match) but is also actually usable that its file system can be parsed and the expected evidence file can be located and opened from within the image itself.

## 6.1 Validation Method

Method used: FTK Imager 'Add Evidence Item'

## 6.2 Option 1 : FTK Imager

FTK Imager mounts the image logically (read-only, in its own interface) and parses its file system, letting you browse it exactly like the original USB without ever writing to the image file.

![Evidence screenshot](images/image14.png)

FTK Imager file tree with the image added as evidence, showing CIP-B102-Lab4-Evidence expanded

![Evidence screenshot](images/image15.png)

Basiru_Aliyu.txt selected within FTK Imager, showing its content in the preview pane

## Conclusion

the USB was prepared with known evidence, imaged using FTK imager, and the resulting image was verified via matching MD5/SHA-1 hashes against the source. The presence of Basiru_Aliyu.txt was confirmed within the acquired image using FTK imager, demonstrating that the acquisition was both forensically sound (unaltered, verifiable copy) and practically usable (content is recoverable and readable).
