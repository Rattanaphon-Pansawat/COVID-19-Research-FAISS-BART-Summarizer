# AI-Driven Multi-Document Summarization for COVID-19 Research Literature

ระบบ AI สำหรับค้นคืนและสรุปบทคัดย่อจากงานวิจัย COVID-19 จำนวน **50,000** รายการอย่างรวดเร็ว โดยใช้ **Sentence Transformers**, **FAISS**, และ **BART** เพื่อสนับสนุนนักวิจัยในการเข้าถึงองค์ความรู้ทางการแพทย์อย่างมีประสิทธิภาพ

## 🎯 ภาพรวมโครงการ (Project Overview)

โครงการนี้พัฒนาขึ้นเพื่อจัดการกับปริมาณงานวิจัย $\text{COVID-19}$ ที่มีจำนวนมหาศาล ระบบได้ผสานรวมเทคนิคการค้นคืนสารสนเทศที่แม่นยำทางความหมาย (Semantic Search) เข้ากับการสรุปเชิงความหมาย (Abstractive Summarization) เพื่อช่วยให้นักวิจัยสามารถป้อนคำถาม (Query) และรับข้อความสรุปงานวิจัยที่เกี่ยวข้องได้อย่างรวดเร็ว

## ✨ คุณสมบัติเด่นและสถาปัตยกรรม (Key Features & Architecture)

สถาปัตยกรรมของระบบประกอบด้วย 3 ส่วนหลักที่ทำงานร่วมกัน:

1.  **Semantic Embedding (การแปลงข้อความเป็นเวกเตอร์ความหมาย):**
      * ใช้โมเดล **SentenceTransformer (all-MiniLM-L6-v2)** ในการแปลงบทคัดย่อทั้ง **50,000** รายการ ให้เป็นเวกเตอร์ที่มีขนาด **384 มิติ** เพื่อวัดความคล้ายคลึงทางความหมาย
2.  **Vector Retrieval and Indexing (การค้นคืนด้วยดัชนีเวกเตอร์):**
      * ใช้ไลบรารี **FAISS** (Facebook AI Similarity Search) เพื่อสร้างดัชนีเวกเตอร์ และค้นหาบทความที่เกี่ยวข้อง 5 อันดับแรกได้อย่างรวดเร็ว โดยมีเวลาในการค้นหาเพียง **0.0919 วินาที**
3.  **Abstractive Summarization (การสรุปเชิงความหมาย):**
      * ใช้โมเดล **facebook/bart-large-cnn** ในการสร้างสรุปผลใหม่ที่กระชับและเป็นธรรมชาติจากบทความที่ค้นคืนมาได้

## 📦 ไฟล์ใน Repository (Repository Contents)

| ชื่อไฟล์ | คำอธิบาย |
| :--- | :--- |
| **`project_NLP.ipynb`** | โค้ด $\text{Jupyter}$ $\text{Notebook}$ หลักที่ใช้ในการรันระบบทั้งหมด |
| **`README.md`** | ไฟล์คำอธิบายโครงการนี้ |

## 🛠️ เทคโนโลยีที่ใช้ (Technology Stack)

| หมวดหมู่ | เทคโนโลยี |
| :--- | :--- |
| **ภาษาหลัก** | Python |
| **การค้นคืน (Retrieval)** | FAISS (IndexFlatL2) |
| **การทำ Embedding** | SentenceTransformers (all-MiniLM-L6-v2) |
| **การสรุปผล (Summarization)** | Hugging Face Transformers (facebook/bart-large-cnn) |
| **ชุดข้อมูล** | COVID-19 Open Research Dataset (CORD-19) |

-----

## 🚀 การติดตั้งและเรียกใช้งาน (Installation & Setup)

### 1\. การติดตั้ง Dependencies

```bash
# Clone Repository
git clone https://github.com/YourUsername/COVID-19-Research-FAISS-BART-Summarizer.git
cd COVID-19-Research-FAISS-BART-Summarizer

# ติดตั้งไลบรารีที่จำเป็น
pip install torch transformers sentence-transformers faiss-cpu pandas numpy
```

### 2\. การเตรียมชุดข้อมูล (Data Preparation) - *สำคัญมาก*

เนื่องจากไฟล์ชุดข้อมูล **`metadata.csv`** มีขนาดใหญ่ คุณต้องดาวน์โหลดด้วยตนเอง:

1.  **ดาวน์โหลดไฟล์:** ดาวน์โหลดไฟล์ **`metadata.csv`** โดยตรงจากแหล่งที่มาของ **CORD-19 Dataset** (เช่น [Kaggle - CORD-19 Dataset](https://www.kaggle.com/datasets/allen-institute-for-ai/CORD-19-research-challenge))
2.  **จัดวางไฟล์:** นำไฟล์ **`metadata.csv`** ที่ดาวน์โหลดมา **วางไว้ในโฟลเดอร์เดียวกัน** กับไฟล์ **`project_NLP.ipynb`**

### 3\. รันระบบ

  * เปิดไฟล์ **`project_NLP.ipynb`** ใน $\text{Google}$ $\text{Colab}$ หรือ $\text{Jupyter}$ $\text{Notebook}$
  * รัน $\text{Cell}$ โค้ดตามลำดับเพื่อทำ $\text{Data}$ $\text{Cleaning}$, $\text{Embedding}$ $\mathbf{50,000}$ รายการ, สร้างดัชนี $\text{FAISS}$, และทดสอบการค้นคืนและการสรุปผล

## 📖 ตัวอย่างการใช้งาน (Usage Example)

| ส่วนประกอบ | รายละเอียด |
| :--- | :--- |
| **Input Query** | "What are the effects of masks against virus transmission?" |
| **Result 1 (Relevant Title)** | Adverse skin reactions following different types of mask usage... |
| **Generated Summary** | Wearing a mask is beneficial in lowering the risk of virus transmission. However, this measure is also known to cause various facial skin problems. The incidence might differ with the type of mask used. |