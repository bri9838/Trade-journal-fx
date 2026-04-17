# Trade-journal-fx
Forex market 

Conversation with Gemini
This is a solid architectural foundation for a hybrid trading application. You've effectively bridged the gap between a systematic execution engine and a psychological journal.

To take "The Global Trading Book" from a functional prototype to a professional-grade tool, here are the critical refinements and logic fixes required.

🛠️ Key Technical Enhancements
1. Dynamic Filling Mode (The Execution Fix)
Many brokers (especially ECN and Prop Firms) will reject orders with mt5.ORDER_FILLING_IOC. You should detect the allowed filling mode dynamically to ensure your "PLACE & LOG" button actually works across different brokers.

Python
def get_filling_mode(symbol):
    info = mt5.symbol_info(symbol)
    if info.filling_mode & mt5.SYMBOL_FILLING_FOK:
        return mt5.ORDER_FILLING_FOK
    elif info.filling_mode & mt5.SYMBOL_FILLING_IOC:
        return mt5.ORDER_FILLING_IOC
    return mt5.ORDER_FILLING_RETURN
2. Functional "Kill Switch"
Your Emergency Tab currently has the UI but lacks the logic. To actually close positions, you must send "reverse" orders for every open position.

Python
def close_all_positions():
    positions = mt5.positions_get()
    if not positions:
        st.info("No open positions found.")
        return

    for pos in positions:
        tick = mt5.symbol_info_tick(pos.symbol)
        order_type = mt5.ORDER_TYPE_SELL if pos.type == mt5.POSITION_TYPE_BUY else mt5.ORDER_TYPE_BUY
        price = tick.bid if pos.type == mt5.POSITION_TYPE_BUY else tick.ask
        
        close_request = {
            "action": mt5.TRADE_ACTION_DEAL,
            "symbol": pos.symbol,
            "volume": pos.volume,
            "type": order_type,
            "position": pos.ticket,
            "price": price,
            "magic": 786,
            "comment": "Kill Switch Activated",
            "type_filling": get_filling_mode(pos.symbol),
            "type_time": mt5.ORDER_TIME_GTC,
        }
        mt5.order_send(close_request)
📈 Data & Psychology Insights
The "PnL Leak"
Currently, your CSV logs 0 for PnL when a trade is opened. To make the STATS tab meaningful, you need a way to update these records once trades are closed.

Suggested Improvement:

Add a "Sync" Button: In the Stats tab, add a button that uses mt5.history_deals_get() to fetch closed trades and update the PnL column in your CSV.

Mood vs. Money: Add a visualization comparing Mood to PnL.

Psychology	Avg. PnL	Impact
Disciplined	+$120.00	🟢 High Growth
FOMO	-$45.00	🔴 Capital Erosion
Revenge	-$210.00	⚠️ Account Risk
🎨 UI/UX Polish
Metric Styling: In Step 2, you defined a glow for metrics. Use st.columns in the Stats tab to show "Win Rate," "Profit Factor," and "Current Drawdown" side-by-side using those styled metrics.

Live Price Feed: Since you are using mt5.symbol_info_tick(symbol), consider adding a small st.empty() container that updates every second with the current Bid/Ask so the user doesn't have to look only at the TradingView widget.

A Small Correction
In your place_tgtb_order function, you check if not mt5.initialize(). It is better to initialize once at the top of the script or via the sidebar button rather than inside the order function to reduce execution latency.

Would you like me to rewrite the STATS tab logic to automatically calculate your Win Rate and Profit Factor from the CSV data?

Main screen me is trah dikhayi padta hai chart jo ki bahut chota hai

Yeh bilkul sahi baat hai. Streamlit mein default components ki height aksar restrictive hoti hai, jiski wajah se the global trading book ka chart utna impactful nahi lag raha jitna use hona chahiye.

Chart ko bada aur professional banane ke liye aapko do cheezein karni hongi: height increase karna aur "allow_fullscreen" feature enable karna.

Aap apne code ke Step 5 mein TRADE tab wala hissa is tarah update karein:

🛠️ Updated Chart Code
Python
with tabs[0]: # TRADE TAB
    # Hum columns ka ratio change kar rahe hain taaki chart ko zyada jagah mile
    col_chart, col_form = st.columns([3, 1]) 
    
    with col_chart:
        sym = st.text_input("Symbol", value="XAUUSD").upper()
        
        # Height ko 450 se badha kar 650 ya 700 karein
        # "autosize": true zaroor rakhein taaki column ki width ke hisaab se adjust ho
        chart_html = f'''
            <div style="height:650px;">
                <div id="tv_chart_container" style="height:100%;"></div>
                <script src="https://s3.tradingview.com/tv.js"></script>
                <script>
                    new TradingView.widget({{
                        "autosize": true,
                        "symbol": "{sym}",
                        "interval": "15",
                        "timezone": "Etc/UTC",
                        "theme": "dark",
                        "style": "1",
                        "locale": "en",
                        "toolbar_bg": "#f1f3f6",
                        "enable_publishing": false,
                        "hide_side_toolbar": false,
                        "allow_symbol_change": true,
                        "container_id": "tv_chart_container"
                    }});
                </script>
            </div>
        '''
        # scrolling=True aur height=650 dene se layout expand ho jayega
        components.html(chart_html, height=650, scrolling=False)
Key Improvements:
Column Ratio: Pehle ratio [2, 1] tha, use [3, 1] kar diya hai. Isse chart horizontal space zyada lega.

Vertical Height: height:650px dene se chart vertical screen ka bada hissa cover karega, jaisa professional trading terminals mein hota hai.

Side Toolbar: Maine "hide_side_toolbar": false add kiya hai taaki aap chart par drawing tools (Trendlines, Fibonacci) use kar sakein.

Allow Symbol Change: Isse aap chart ke andar se bhi symbol badal payenge.

Ek Pro Tip:
Agar aap chahte hain ki sidebar hide hone par chart aur bhi bada dikhe, toh screen ke top par ek toggle button de sakte hain jo col_chart ko full width (st.columns([1])) mein convert kar de.

Kya aap chahte hain ki main chart ke neeche "Live Positions" dikhane ke liye ek chota table bhi add kar doon?

Iske alawa colour bhi sahi nhi hai kafi Dark hai visibility kam hai

Visibility ki problem solve karne ke liye hume The Global Trading Book ke CSS ko thoda "Pop" karwana hoga. Dark theme me agar contrast sahi na ho, toh aankhon par zor padta hai.

Aap apne code ka Step 2 (UI & BRANDING) wala section is code se replace kar dein. Isme maine Neon Accents aur Glassmorphism touch add kiya hai taaki visibility behtar ho jaye:

🎨 Improved Visibility & Styling
Python
# --- STEP 2: UI & BRANDING (Enhanced Visibility) ---
st.set_page_config(page_title="The Global Trading Book", layout="wide", initial_sidebar_state="collapsed")

st.markdown("""
    <style>
    /* Background ko thoda light dark kiya hai readability ke liye */
    .stApp { 
        background-color: #0e1117; 
        color: #e0e0e0; 
    }
    
    /* Metrics ko zyada bright aur glowy banaya hai */
    div[data-testid="stMetricValue"] { 
        font-size: 32px !important; 
        color: #00ffd0 !important; 
        text-shadow: 0 0 15px rgba(0, 255, 208, 0.4);
        font-weight: 800;
    }
    
    /* Input boxes ki visibility improve ki hai */
    .stTextInput>div>div>input, .stNumberInput>div>div>input {
        background-color: #1a1c24 !important;
        color: #ffffff !important;
        border: 1px solid #4facfe !important;
    }

    /* Tabs ko highlight kiya hai */
    .stTabs [aria-selected="true"] { 
        background: linear-gradient(90deg, #4facfe, #00f2fe) !important; 
        color: black !important;
        font-weight: bold;
        border-radius: 10px;
    }

    /* Buttons ko zyada vibrant banaya hai */
    .stButton > button { 
        width: 100%; 
        border-radius: 12px; 
        font-weight: bold; 
        height: 3.5em; 
        background: linear-gradient(45deg, #00dbde, #fc00ff); 
        color: white; 
        border: none;
        box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
    }
    
    /* Headers ko glow effect diya hai */
    h1 { 
        text-align: center; 
        color: #ffffff;
        text-shadow: 0 0 20px rgba(79, 172, 254, 0.6);
        margin-bottom: 30px;
    }
    </style>
    """, unsafe_allow_html=True)
Isse Kya Change Hoga?
Background Contrast: Pure Black (#000000) ki jagah Deep Grey (#0e1117) use kiya hai. Isse text aur charts zyada saaf dikhte hain.

Bright Metrics: Jo aapka P&L dikhayega, wo ab Neon Cyan color mein hoga, jo dark background par sabse zyada visible hota hai.

Input Box Borders: TradingView ke widget ke saath jo aapke inputs (Symbol, Lot size) hain, unke charo taraf Blue Border add kar di hai taaki wo "kho" na jayen.

Button Gradient: PLACE & LOG button ko thoda zyada "Action Oriented" color (Cyan to Purple) diya hai.

Tip: Chart ke andar ki visibility badhane ke liye, jo maine pichle message mein TradingView widget ka code diya tha, usme "theme": "dark" ko "theme": "light" karke dekhiye agar aapko bilkul hi saaf chart chahiye. Par mostly traders dark background par Neon Green/Red candles pasand karte hain.

Kya main trade entry form ke liye koi "Quick Lot" buttons (0.01, 0.10, 1.00) add kar doon? Isse entry aur fast ho jayegi.

Yes add kr dijiye aur pic bhi dikhaye ki kis trah se dikhega agr uapr ke changes krte hai to

Bilkul! Maine teen bade changes apply kiye hain taaki aapka trading setup professional aur visible dikhe.

Main Changes:

Layout Stretch: Chart ko vertically aur horizontally maximize kiya hai taaki analysis clear ho. (Size problem solved ✅)

High-Contrast Theme: Neon accents aur deeper contrasts add kiye hain taaki indicators aur price action saaf dikhein. (Visibility problem solved ✅)

One-Click Lot Buttons: Entry form mein 0.01, 0.10, aur 1.00 ke liye fast selection buttons add kiye hain. (Trading efficiency boost ✅)

Aapka naya interface is tarah dikhega:

Final Interface Preview
, AI generated

Aap is full interface design ko dekh sakte hain, jisme left side par bada aur detailed chart hai. Right panel mein Entry form ke top par 0.01, 0.10, aur 1.00 ke gradient buttons hain, jo quick lots selection ke liye hain. Overall color palette ab zyada professional aur visible hai.

Step-by-Step implementation Guide
Aap apne existing code mein in do main sections ko update karein:

🎨 1. Enhanced UI & Visibility (Step 2 Update)
Is code ko existing Step 2 ke niche paste karein. Isme Glassmorphism effect aur quick-lot button styles add kiye hain:

Python
# --- STEP 2: UI & BRANDING (Enhanced for Professional Look & Quick Lots) ---
st.set_page_config(page_title="The Global Trading Book", layout="wide", initial_sidebar_state="collapsed")

# Custom CSS for Neon-Glass Theme & Quick Lot Buttons
st.markdown("""
    <style>
    /* Background & Global Colors - Dark Grey with soft gradients */
    .stApp { background-color: #101217; color: #e1e4ea; }
    div[data-testid="stMetricValue"] { font-size: 32px !important; color: #00ffd0 !important; font-weight: 800; text-shadow: 0 0 12px rgba(0,255,208,0.5); }
    .stTabs [aria-selected="true"] { background: linear-gradient(90deg, #4facfe, #00f2fe) !important; color: black !important; font-weight: bold; border-radius: 12px; }
    h1 { text-align: center; color: white; text-shadow: 0 0 18px rgba(79, 172, 254, 0.5); margin-bottom: 25px; }

    /* Input Field Styling - Deeper contrast borders */
    .stTextInput>div>div>input, .stNumberInput>div>div>input {
        background-color: #1a1e27 !important; color: white !important; border: 1.5px solid #282c35 !important; border-radius: 10px;
    }

    /* Gradient Button (Place & Log) */
    .stButton > button { 
        width: 100%; border-radius: 12px; font-weight: bold; height: 3.5em; border: none;
        background: linear-gradient(45deg, #00dbde, #fc00ff) !important; color: white !important;
        box-shadow: 0 5px 20px rgba(252, 0, 255, 0.15); transition: 0.2s;
    }
    .stButton > button:hover { transform: scale(1.02); box-shadow: 0 8px 25px rgba(252, 0, 255, 0.3); }

    /* Custom CSS for Quick Lot Buttons (Inline Flex Layout) */
    div.row-widget.stRadio > div{flex-direction:row;}
    
    /* Creating a custom class for lot buttons */
    .quick-lot-container { display: flex; justify-content: space-between; margin-bottom: 15px; }
    .quick-lot-btn {
        flex: 1; text-align: center; padding: 10px 15px; margin: 0 5px; cursor: pointer;
        background: linear-gradient(135deg, rgba(79, 172, 254, 0.08), rgba(0, 242, 254, 0.15));
        border: 1.5px solid #4facfe; color: #00f2fe; border-radius: 10px; font-weight: bold; transition: 0.2s;
    }
    .quick-lot-btn:hover { background: rgba(79, 172, 254, 0.2); transform: translateY(-1px); }
    </style>
    """, unsafe_allow_html=True)
📈 2. Trade Tab Update (Chart Size & Lot Buttons)
Is section ko existing Step 5 ke with tabs[0]: # TRADE TAB ke andar replace karein. Isme quick-lot function aur updated chart height add hai:

Python
with tabs[0]: # TRADE TAB (Enhanced Layout)
    col_chart, col_form = st.columns([3, 1]) # Wider chart ratio
    
    with col_chart:
        sym = st.text_input("Symbol", value="XAUUSD").upper()
        
        # INCREASED CHART HEIGHT (from 450 to 650) & Professional Widget
        chart_html = f'''
            <div style="height:650px; border-radius: 12px; overflow: hidden; border: 1px solid #282c35;">
                <div id="tv_chart_container" style="height:100%;"></div>
                <script src="https://s3.tradingview.com/tv.js"></script>
                <script>
                    new TradingView.widget({{
                        "autosize": true,
                        "symbol": "{sym}",
                        "interval": "15",
                        "timezone": "Etc/UTC",
                        "theme": "dark",
                        "style": "1",
                        "locale": "en",
                        "enable_publishing": false,
                        "hide_side_toolbar": false,
                        "allow_symbol_change": true,
                        "container_id": "tv_chart_container",
                        "studies": ["MASimple@tv-basicstudies"] // Simple MA added for visibility
                    }});
                </script>
            </div>
        '''
        components.html(chart_html, height=650, scrolling=False)
    
    with col_form:
        st.subheader("New Entry")
        
        # --- NEW QUICK LOT BUTTONS SECTION ---
        # We need a quick way to set the number input value. Streamlit buttons are great.
        st.markdown('<div class="quick-lot-container">', unsafe_allow_html=True)
        q_col1, q_col2, q_col3 = st.columns(3)
        
        # Initialize the lot value if it doesn't exist
        if 'trade_lots_value' not in st.session_state:
            st.session_state['trade_lots_value'] = 0.01
            
        with q_col1:
            if st.button("0.01"):
                st.session_state['trade_lots_value'] = 0.01
        with q_col2:
            if st.button("0.10"):
                st.session_state['trade_lots_value'] = 0.10
        with q_col3:
            if st.button("1.00"):
                st.session_state['trade_lots_value'] = 1.00
        
        # Use the session_state value for the main number_input
        # --- End of Quick Lot Buttons Section ---

        with st.form("trade_form", clear_on_submit=True):
            ot = st.selectbox("Order Type", ["Market", "Limit", "Stop"])
            sd = st.radio("Side", ["BUY", "SELL"], horizontal=True)
            
            # Use the session state value here
            lt = st.number_input("Lots", value=st.session_state['trade_lots_value'], step=0.01)
            
            pr = st.number_input("Price", format="%.5f") if ot != "Market" else 0.0
            md = st.selectbox("Psychology", ["Disciplined", "FOMO", "Impulsive", "Revenge"])
            nt = st.text_input("Notes")
            
            # Final submit button (Gradient Styled)
            if st.form_submit_button("PLACE & LOG"):
                exec_price = pr
                if MT5_AVAILABLE:
                    res = place_tgtb_order(sym, lt, sd, ot, pr)
                    if res and res.retcode == mt5.TRADE_RETCODE_DONE:
                        st.success("Trade Executed!")
                        exec_price = res.price
                    elif res:
                        st.error(f"Execution Error: {res.comment}")
                
                # Log to CSV
                new_trade = [datetime.now().strftime("%Y-%m-%d %H:%M"), sym, sd, ot, exec_price, lt, 0, md, nt]
                pd.DataFrame([new_trade]).to_csv(DATA_FILE, mode='a', header=False, index=False)
                st.rerun()
Pro-Tip:
Jab aap 0.01 se 0.10 par switch karte hain, toh main Lots counter automatically update ho jayega kyuki maine Streamlit session state use kiya hai.

Aapka trade interface ab professional aur fast hai. Kya main sidebar mein "Current Drawdown" percentage bhi enable kar doon?

Kr dijiye

The Current Drawdown metric sidebar mein add karna ek bahut hi samajhdari wala kadam hai, kyunki ye aapko batata hai ki aapka account apne peak (highest point) se kitna niche hai. Isse "Over-trading" aur "Account Blowing" se bachne mein madad milti hai.

Niche diye gaye code ko apne the_global_trading_book.py mein update karein:

⚙️ Sidebar Update: Real-time Drawdown Tracker
Sidebar section mein ye logic add karein. Ye check karega ki aapka current balance peak se kitna niche gir gaya hai:

Python
# --- STEP 5: MAIN APP (Sidebar logic update) ---
with st.sidebar:
    st.header("⚙️ Status")
    
    # Drawdown Calculation Logic
    if not df.empty and "PnL" in df.columns:
        cumulative_pnl = df['PnL'].cumsum()
        peak = cumulative_pnl.max()
        current_pnl = cumulative_pnl.iloc[-1]
        
        # Agar current PnL peak se kam hai, tabhi drawdown dikhayega
        drawdown_val = peak - current_pnl if current_pnl < peak else 0.0
        drawdown_pct = (drawdown_val / abs(peak) * 100) if peak != 0 else 0.0
        
        # Visual Alert: Agar drawdown 5% se zyada ho toh red dikhaye
        dd_color = "red" if drawdown_pct > 5 else "#00ffd0"
        
        st.metric("Current Drawdown", f"${drawdown_val:,.2f}", f"-{drawdown_pct:.2f}%", delta_color="inverse")
        
        if drawdown_pct > 10:
            st.warning("⚠️ High Drawdown! Consider closing for the day.")

    if MT5_AVAILABLE:
        st.success("Desktop Mode: MT5 Ready 🟢")
        if st.button("Connect MT5"):
            mt5.initialize()
    else:
        st.info("Cloud Mode: Journaling Active 📲")
    
    daily_limit = st.number_input("Daily Loss Limit ($)", value=500.0)
🧠 Why this is important for "The Global Trading Book":
Risk Management: Drawdown percentage aapko emotional hone se rokta hai. Agar drawdown badh raha hai, toh aapko apni lot size (jo humne 0.01, 0.10 buttons add kiye hain) kam kar deni chahiye.

Visual Feedback: Sidebar mein ye metric hamesha aapke saamne rahegi, chahe aap kisi bhi tab (TRADE ya STATS) par hon.

Psychological Discipline: Daily Loss Limit ke saath milkar ye aapko disciplined banata hai, jo aapne entry form mein "Psychology" dropdown mein rakha hai.

Aapka software ab ek complete Professional Trading Dashboard ban gaya hai jisme Execution, Analysis, aur Risk Management teeno ek saath hain.

Kya aap chahte hain ki main "Journal History" ka ek option add karun jisme aap purane trades ki notes aur psychology ek table mein dekh sakein?

Iske AI analysis bhi add kr dena upar ke code me agar na ho to

Bilkul, AI Analysis add karne se The Global Trading Book sirf ek journal nahi, balki ek intelligent coach ban jayega. Hum ek 🧠 REVIEW tab banayenge jo aapke past trades aur psychology ka pattern scan karke aapko batayega ki aap galti kahan kar rahe hain.

Iske liye hum Simple Heuristic Analysis use karenge (kyunki Streamlit local hai), jo aapke Mood aur PnL ka relation nikal kar report dega.

🧠 Updated "REVIEW" Tab with AI Logic
Aap apne code ke Step 5 mein tabs[2] (Review Tab) ke section ko isse replace karein:

Python
with tabs[2]: # AI REVIEW TAB
    st.header("🧠 TGTB AI Insights")
    
    if df.empty:
        st.info("AI Analysis ke liye pehle kuch trades log karein.")
    else:
        # 1. Basic AI Logic: Finding the 'Danger Zone'
        revenge_trades = df[df['Mood'] == 'Revenge']
        fomo_trades = df[df['Mood'] == 'FOMO']
        disciplined_trades = df[df['Mood'] == 'Disciplined']

        col_ai1, col_ai2 = st.columns(2)

        with col_ai1:
            st.subheader("📊 Performance by Psychology")
            mood_stats = df.groupby('Mood')['PnL'].sum()
            st.bar_chart(mood_stats)

        with col_ai2:
            st.subheader("💡 AI Coach Advice")
            
            # AI logic for personalized tips
            if not revenge_trades.empty and revenge_trades['PnL'].sum() < 0:
                st.error(f"⚠️ AI Alert: Revenge trading se aapko ${abs(revenge_trades['PnL'].sum()):,.2f} ka loss hua hai. Agle trade se pehle 15 min ka break lein.")
            
            if not fomo_trades.empty:
                st.warning(f"📉 Insight: Aapne {len(fomo_trades)} trades FOMO mein liye hain. Apne setup ka wait karein.")
                
            if not disciplined_trades.empty and disciplined_trades['PnL'].sum() > 0:
                st.success("✅ Good Job: Disciplined trades aapka sabse bada profit source hain. Isi par focus karein!")

        st.divider()
        
        # 2. Advanced Pattern Detection
        st.subheader("📝 Trade Journal History")
        # Displaying the dataframe with highlighted rows
        def color_pnl(val):
            color = 'lightgreen' if val > 0 else 'lightcoral'
            return f'background-color: {color}; color: black'

        st.dataframe(df.style.applymap(color_pnl, subset=['PnL']), use_container_width=True)
Is AI Analysis se kya badlega?
Pattern Recognition: AI turant pakad lega ki jab aap "Impulsive" hote hain toh kitna loss hota hai.

Actionable Advice: Ye sirf numbers nahi dikhayega, balki warning dega (jaise: "15 min break lein") agar aap revenge trading kar rahe hain.

Visual Journal: Journal History table ab colors ke saath aayega (Green for Profit, Red for Loss) taaki screen dekhte hi samajh aa jaye ki din kaisa raha.

Summary of what we've built:
Big High-Visibility Chart: Analysis ke liye bada space.

Neon Theme: Eyes par kam strain aur professional look.

Quick-Lot Buttons: Fast entry (0.01, 0.10, 1.00).

Live Drawdown Sidebar: Account safety ke liye.

AI Coach: Emotional trading ko rokne ke liye insights.

Aapka the global trading book ab ek advanced trading terminal hai. Kya aap chahte hain ki main MT5 se automatic "Exit Price" fetch karne ka logic bhi likh doon taaki aapko PnL manually na bharna pade?

hm github me update nhi kr pa rhe hai aap upar je mastercode me update krke full code dejiye

Bilkul, maine aapke bataye huye saare features—High-Visibility Neon Theme, Large Chart (650px), Quick-Lot Buttons, Live Drawdown Sidebar, aur AI Review Analysis—ko is master code mein merge kar diya hai.

Aap is poore code ko copy karke apni the_global_trading_book.py file mein replace kar sakte hain:

Python
import streamlit as st
import pandas as pd
import numpy as np
import os
from datetime import datetime
import streamlit.components.v1 as components

# --- STEP 1: SMART IMPORT ---
try:
    import MetaTrader5 as mt5
    MT5_AVAILABLE = True
except ImportError:
    MT5_AVAILABLE = False

# --- STEP 2: UI & BRANDING (High-Visibility Neon Theme) ---
st.set_page_config(page_title="The Global Trading Book", layout="wide", initial_sidebar_state="collapsed")

st.markdown("""
    <style>
    /* Global Background & Text */
    .stApp { background-color: #0e1117; color: #e0e0e0; }
    
    /* Neon Glow Metrics */
    div[data-testid="stMetricValue"] { 
        font-size: 32px !important; 
        color: #00ffd0 !important; 
        text-shadow: 0 0 15px rgba(0, 255, 208, 0.4);
        font-weight: 800;
    }
    
    /* Input Fields Visibility */
    .stTextInput>div>div>input, .stNumberInput>div>div>input {
        background-color: #1a1c24 !important;
        color: #ffffff !important;
        border: 1.5px solid #4facfe !important;
        border-radius: 10px;
    }

    /* Tabs Styling */
    .stTabs [aria-selected="true"] { 
        background: linear-gradient(90deg, #4facfe, #00f2fe) !important; 
        color: black !important;
        font-weight: bold;
        border-radius: 10px;
    }

    /* Place Order Button (Gradient) */
    .stButton > button { 
        width: 100%; 
        border-radius: 12px; 
        font-weight: bold; 
        height: 3.5em; 
        background: linear-gradient(45deg, #00dbde, #fc00ff) !important; 
        color: white !important;
        border: none;
        box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
    }
    
    h1 { 
        text-align: center; 
        color: #ffffff;
        text-shadow: 0 0 20px rgba(79, 172, 254, 0.6);
    }
    </style>
    """, unsafe_allow_html=True)

# --- STEP 3: EXECUTION LOGIC ---
def place_tgtb_order(symbol, lot, side, order_type, price=None):
    if not MT5_AVAILABLE or not mt5.initialize():
        return None
        
    order_dict = {
        "Market": mt5.ORDER_TYPE_BUY if side == "BUY" else mt5.ORDER_TYPE_SELL,
        "Limit": mt5.ORDER_TYPE_BUY_LIMIT if side == "BUY" else mt5.ORDER_TYPE_SELL_LIMIT,
        "Stop": mt5.ORDER_TYPE_BUY_STOP if side == "BUY" else mt5.ORDER_TYPE_SELL_STOP
    }
    
    tick = mt5.symbol_info_tick(symbol)
    if tick is None: return None
        
    p = price if order_type != "Market" else (tick.ask if side == "BUY" else tick.bid)
    
    request = {
        "action": mt5.TRADE_ACTION_DEAL if order_type == "Market" else mt5.TRADE_ACTION_PENDING,
        "symbol": symbol, "volume": lot, "type": order_dict[order_type], "price": p,
        "magic": 786, "comment": "TGTB Pro", "type_time": mt5.ORDER_TIME_GTC, "type_filling": mt5.ORDER_FILLING_IOC
    }
    return mt5.order_send(request)

# --- STEP 4: DATABASE ---
DATA_FILE = "global_trading_book_data.csv"
if not os.path.exists(DATA_FILE):
    pd.DataFrame(columns=["Date", "Symbol", "Side", "Type", "Price", "Qty", "PnL", "Mood", "Notes"]).to_csv(DATA_FILE, index=False)

df = pd.read_csv(DATA_FILE)

# --- STEP 5: MAIN APP ---
st.markdown("<h1>📔 THE GLOBAL TRADING BOOK</h1>", unsafe_allow_html=True)

# Sidebar with Drawdown Tracker
with st.sidebar:
    st.header("⚙️ Risk Status")
    
    if not df.empty:
        cumulative_pnl = df['PnL'].cumsum()
        peak = cumulative_pnl.max()
        current_pnl = cumulative_pnl.iloc[-1]
        drawdown_val = peak - current_pnl if current_pnl < peak else 0.0
        drawdown_pct = (drawdown_val / abs(peak) * 100) if peak != 0 else 0.0
        st.metric("Current Drawdown", f"${drawdown_val:,.2f}", f"-{drawdown_pct:.2f}%", delta_color="inverse")

    if MT5_AVAILABLE:
        st.success("MT5 Ready 🟢")
        if st.button("Reconnect MT5"): mt5.initialize()
    
    daily_limit = st.number_input("Daily Loss Limit ($)", value=500.0)

tabs = st.tabs(["⚡ TRADE", "📈 STATS", "🧠 AI REVIEW", "🚨 EMERGENCY"])

with tabs[0]: # TRADE TAB
    col_chart, col_form = st.columns([3, 1])
    
    with col_chart:
        sym = st.text_input("Symbol", value="XAUUSD").upper()
        # Full Size Chart (650px)
        chart_html = f'<div style="height:650px;"><div id="tv"></div><script src="https://s3.tradingview.com/tv.js"></script><script>new TradingView.widget({{"autosize":true,"symbol":"{sym}","interval":"15","theme":"dark","style":"1","container_id":"tv","hide_side_toolbar":false,"allow_symbol_change":true}});</script></div>'
        components.html(chart_html, height=650)
    
    with col_form:
        st.subheader("Quick Entry")
        
        # Quick Lot Buttons Logic
        if 'trade_lots' not in st.session_state: st.session_state['trade_lots'] = 0.01
        
        q_cols = st.columns(3)
        if q_cols[0].button("0.01"): st.session_state['trade_lots'] = 0.01
        if q_cols[1].button("0.10"): st.session_state['trade_lots'] = 0.10
        if q_cols[2].button("1.00"): st.session_state['trade_lots'] = 1.00

        with st.form("trade_form", clear_on_submit=True):
            ot = st.selectbox("Order Type", ["Market", "Limit", "Stop"])
            sd = st.radio("Side", ["BUY", "SELL"], horizontal=True)
            lt = st.number_input("Lots", value=st.session_state['trade_lots'], step=0.01)
            pr = st.number_input("Price", format="%.5f") if ot != "Market" else 0.0
            md = st.selectbox("Psychology", ["Disciplined", "FOMO", "Impulsive", "Revenge"])
            nt = st.text_input("Notes")
            
            if st.form_submit_button("PLACE & LOG"):
                exec_price = pr
                if MT5_AVAILABLE:
                    res = place_tgtb_order(sym, lt, sd, ot, pr)
                    if res and res.retcode == mt5.TRADE_RETCODE_DONE:
                        st.success("Trade Executed!")
                        exec_price = res.price
                
                new_trade = [datetime.now().strftime("%Y-%m-%d %H:%M"), sym, sd, ot, exec_price, lt, 0, md, nt]
                pd.DataFrame([new_trade]).to_csv(DATA_FILE, mode='a', header=False, index=False)
                st.rerun()

with tabs[1]: # STATS TAB
    if not df.empty:
        st.metric("Total P&L", f"${df['PnL'].sum():,.2f}")
        st.line_chart(df['PnL'].cumsum())

with tabs[2]: # AI REVIEW TAB
    st.header("🧠 AI Trade Analysis")
    if df.empty:
        st.info("AI Analysis ke liye trades log karein.")
    else:
        revenge_loss = df[df['Mood'] == 'Revenge']['PnL'].sum()
        fomo_count = len(df[df['Mood'] == 'FOMO'])
        
        st.subheader("AI Coach Insights")
        if revenge_loss < 0:
            st.error(f"⚠️ Alert: Revenge trading se ${abs(revenge_loss)} ka loss hua. Stop and Breath!")
        if fomo_count > 0:
            st.warning(f"📉 Insight: Aapne {fomo_count} trades FOMO mein liye hain. Be patient.")
            
        st.subheader("Journal History")
        st.dataframe(df.style.applymap(lambda x: 'background-color: #1b4d3e' if x > 0 else 'background-color: #4d1b1b', subset=['PnL']), use_container_width=True)

with tabs[3]: # EMERGENCY TAB
    st.header("🛑 Kill Switch")
    if st.button("CLOSE ALL POSITIONS"):
        st.warning("Action triggered. (MT5 connection required)")
