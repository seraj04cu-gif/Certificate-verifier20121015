import streamlit as st
from datetime import datetime

# পেজ কনফিগারেশন
st.set_page_config(page_title="সনদ যাচাইকরণ সিস্টেম", layout="centered")

st.title("🎓 অটোমেটেড সনদ যাচাইকরণ ও চিঠি প্রস্তুতকারক")
st.write("শিক্ষার্থীর তথ্য ও সনদ ইনপুট দিয়ে স্বয়ংক্রিয় অফিসিয়াল চিঠি তৈরি করুন।")

st.sidebar.header("📝 চিঠির সাধারণ তথ্য")
recipient = st.sidebar.text_input("প্রাপকের পদবী ও ঠিকানা", placeholder="বরাবর, নিয়ন্ত্রক, ...")
subject = st.sidebar.text_input("চিঠির বিষয়", value="সনদপত্র যাচাইকরণ সংক্রান্ত।")
total_certificates = st.sidebar.number_input("মোট যাচাইকৃত সনদের সংখ্যা", min_value=1, value=50, step=1)

st.header("👤 শিক্ষার্থীর তথ্য")
col1, col2 = st.columns(2)

with col1:
    student_name = st.text_input("শিক্ষার্থীর নাম")
    roll_no = st.text_input("রোল নম্বর")

with col2:
    reg_no = st.text_input("রেজিস্ট্রেশন নম্বর")
    passing_year = st.text_input("পাশের সাল")

# সনদপত্র আপলোড অপশন
uploaded_file = st.file_uploader("📄 শিক্ষার্থীর সনদপত্র আপলোড করুন (PDF, PNG, JPG)", type=["pdf", "png", "jpg", "jpeg"])

if uploaded_file is not None:
    st.success(f"✓ {uploaded_file.name} সফলভাবে সংযুক্ত হয়েছে।")

st.markdown("---")

# চিঠি জেনারেট করার বাটন
if st.button("🖨️ চিঠি তৈরি করুন"):
    if not recipient or not student_name or not roll_no:
        st.error("অনুগ্রহ করে প্রাপক এবং শিক্ষার্থীর প্রয়োজনীয় তথ্যগুলো পূরণ করুন।")
    else:
        current_date = datetime.now().strftime("%d/%m/%Y")
        
        st.subheader("📋 প্রস্তুতকৃত চিঠির খসড়া (Draft):")
        
        # চিঠির ফরম্যাট
        letter_content = f"""
**তারিখ:** {current_date}

{recipient}

**বিষয়: {subject}**

মহোদয়,
আপনার প্রেরিত {total_certificates} টি সার্টিফিকেট যাচাই করে নিম্নলিখিত তথ্য পাওয়া যায়:

উপরিউক্ত বিষয়ের আলোকে জানানো যাচ্ছে যে, দাখিলকৃত সনদপত্রটি রেকর্ডপত্রের সাথে মিলিয়ে যাচাই করা হয়েছে। যাচাইকৃত শিক্ষার্থীর বিবরণ নিচে দেওয়া হলো:

* **শিক্ষার্থীর নাম:** {student_name}
* **রোল নম্বর:** {roll_no}
* **রেজিস্ট্রেশন নম্বর:** {reg_no}
* **পাশের সাল:** {passing_year}

যাচাই অন্তে দেখা যায় যে, উক্ত শিক্ষার্থীর সনদপত্রটি অত্র প্রতিষ্ঠানের রেকর্ড অনুযায়ী **সঠিক ও বৈধ** পাওয়া গিয়েছে।

অতএব, প্রয়োজনীয় ব্যবস্থা গ্রহণের জন্য প্রতিবেদনটি প্রেরণ করা হলো।

ধন্যবাদান্তে,
[আপনার পদবী ও স্বাক্ষর]
        """
        
        # স্ক্রিনে চিঠি প্রদর্শন
        st.markdown(letter_content)
        
        # টেক্সট ফাইল হিসেবে ডাউনলোড করার সুযোগ
        st.download_button(
            label="📥 চিঠিটি ডাউনলোড করুন (Text File)",
            data=letter_content,
            file_name=f"Verification_Letter_{roll_no}.txt",
            mime="text/plain"
        )
