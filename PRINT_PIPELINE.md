# High-Res Print Pipeline Strategy

## 1. The Challenge
The current implementation uses `html2canvas` (Client-Side).
*   **Pros:** Fast, WYSIWYG.
*   **Cons:** Rasterizes text (blurry at print), crashes on large (8K) images, limited to RGB (screen colors).

**Goal:** Allow users to upload 8K images and receive a Vector-Based, 300 DPI PDF suitable for professional printing (Comp Cards).

## 2. Storage Architecture (The "Twin Asset" System)
When a user uploads a Hi-Res Image (e.g., 50MB TIFF/JPEG), we must split the workflow:

1.  **Ingest (Client):** Upload directly to Google Cloud Storage (Signed URL).
2.  **Processing (Cloud Function):**
    *   **Asset A (Web):** Resize to `1920px` WebP (Quality 80). Used for the Website/Preview.
    *   **Asset B (Print):** Keep Original (or convert to high-quality JPEG if TIFF). Stored in Coldline Storage (cheaper) until export is requested.

## 3. PDF Generation Architecture (Server-Side)

### Recommended Library: `react-pdf` (Node.js) or `Puppeteer` (Headless Chrome)
*   **Why `react-pdf`?** It renders React components to **Native PDF primitives** (Vectors). Text is selectable and perfectly sharp. Images are embedded at native resolution.
*   **Why `Puppeteer`?** If `react-pdf` is too hard to style, Puppeteer runs a headless Chrome on the server. We can set the viewport to `300 DPI` and use `page.pdf()`. It's heavier but guarantees 1:1 visual match with the website.

### The Workflow
1.  **User:** Clicks "Download Print PDF" on Dashboard.
2.  **Server Action:** `generateCompCard({ userId, layoutId })`.
3.  **Fetch:** Retrieve the **Original High-Res** image URLs from GCS (not the web versions).
4.  **Render (Server):**
    *   Initialize PDF Document (5.5" x 8.5").
    *   Place Text (Name, Stats) as Vectors.
    *   Place Images: Scale the 8K image down to exactly the dimensions needed at 300 DPI (e.g., if the image slot is 5 inches wide, we need 1500px. If the source is 8000px, we downsample to 1500px to optimize PDF size while maintaining max quality).
5.  **Deliver:** Stream PDF bytes to client.

## 4. Migration Plan

### Step 1: Fix Storage
*   Update `upload` logic to store the `original_path` in the database alongside the `web_path`.

### Step 2: Create Generator Service
*   Create a simple Node.js script (or Next.js API Route) using `@react-pdf/renderer`.
*   Build a `<CompCardPDF />` component that mimics the web UI but uses PDF primitives (`<View>`, `<Text>`, `<Image>`).

### Step 3: Connect
*   Replace the client-side `html2canvas` logic with a call to this API.

## 5. Snippet: React-PDF Example
```tsx
import { Document, Page, Text, View, Image, StyleSheet } from '@react-pdf/renderer';

const styles = StyleSheet.create({
  page: { width: '5.5in', height: '8.5in', padding: 10 },
  section: { margin: 10, padding: 10, flexGrow: 1 }
});

export const CompCardPDF = ({ profile, images }) => (
  <Document>
    <Page size={[396, 612]} style={styles.page}> {/* 5.5x8.5" in points */}
      <View style={styles.section}>
        <Image src={images.headshot_original_url} />
        <Text>{profile.name}</Text>
        <Text>{profile.height} | {profile.eyes}</Text>
      </View>
    </Page>
  </Document>
);
```
