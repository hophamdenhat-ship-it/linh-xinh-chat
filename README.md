# linh-xinh-chat
<style>
  @import url('https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@300;400;500;600&family=Playfair+Display:wght@600&display=swap');
  *{box-sizing:border-box;margin:0;padding:0}
  :root{
    --brand:#1a4f8a;--brand-light:#e8f0fb;--brand-mid:#4a7cc7;
    --accent:#c8a84b;--accent-light:#fdf7e8;
    --surface:var(--color-background-primary);
    --surface2:var(--color-background-secondary);
    --border:var(--color-border-tertiary);
    --text:var(--color-text-primary);
    --muted:var(--color-text-secondary);
    --hint:var(--color-text-tertiary);
    --radius:12px;
  }
  #app{font-family:'Be Vietnam Pro',sans-serif;display:flex;flex-direction:column;height:620px;border:0.5px solid var(--border);border-radius:var(--radius);overflow:hidden;background:var(--surface)}
  
  .header{background:var(--brand);padding:14px 18px;display:flex;align-items:center;gap:12px;flex-shrink:0}
  .avatar{width:42px;height:42px;border-radius:50%;background:var(--accent);display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:18px;color:#fff;flex-shrink:0}
  .hinfo{flex:1}
  .hname{font-size:15px;font-weight:600;color:#fff;letter-spacing:0.3px}
  .hrole{font-size:11px;color:rgba(255,255,255,0.75);margin-top:2px}
  .hstatus{display:flex;align-items:center;gap:5px;font-size:11px;color:rgba(255,255,255,0.75)}
  .dot{width:7px;height:7px;border-radius:50%;background:#4ade80;flex-shrink:0}

  .msgs{flex:1;overflow-y:auto;padding:16px;display:flex;flex-direction:column;gap:12px}
  .msgs::-webkit-scrollbar{width:4px}
  .msgs::-webkit-scrollbar-track{background:transparent}
  .msgs::-webkit-scrollbar-thumb{background:var(--border);border-radius:4px}

  .msg{display:flex;gap:8px;align-items:flex-end;max-width:88%}
  .msg.user{align-self:flex-end;flex-direction:row-reverse}
  .bubble{padding:10px 14px;border-radius:16px;font-size:13.5px;line-height:1.6;color:var(--text)}
  .msg.bot .bubble{background:var(--surface2);border:0.5px solid var(--border);border-bottom-left-radius:4px}
  .msg.user .bubble{background:var(--brand);color:#fff;border-bottom-right-radius:4px}
  .msg-avatar{width:28px;height:28px;border-radius:50%;background:var(--brand);display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:600;color:#fff;flex-shrink:0}

  .chips{display:flex;flex-wrap:wrap;gap:6px;padding:0 16px 12px}
  .chip{padding:6px 12px;border-radius:20px;border:0.5px solid var(--brand-mid);background:var(--brand-light);color:var(--brand);font-size:12px;font-family:'Be Vietnam Pro',sans-serif;cursor:pointer;transition:all .15s}
  .chip:hover{background:var(--brand);color:#fff;border-color:var(--brand)}

  .input-row{padding:12px 16px;border-top:0.5px solid var(--border);display:flex;gap:8px;align-items:flex-end;flex-shrink:0;background:var(--surface)}
  #input{flex:1;resize:none;border:0.5px solid var(--border);border-radius:10px;padding:9px 12px;font-size:13.5px;font-family:'Be Vietnam Pro',sans-serif;background:var(--surface2);color:var(--text);outline:none;min-height:38px;max-height:100px;line-height:1.5}
  #input:focus{border-color:var(--brand-mid)}
  #send{width:36px;height:36px;border-radius:10px;background:var(--brand);border:none;cursor:pointer;display:flex;align-items:center;justify-content:center;flex-shrink:0;transition:opacity .15s}
  #send:hover{opacity:.85}
  #send i{color:#fff;font-size:16px}

  .typing{display:flex;gap:4px;padding:10px 14px;background:var(--surface2);border:0.5px solid var(--border);border-radius:16px;border-bottom-left-radius:4px;width:fit-content}
  .typing span{width:7px;height:7px;border-radius:50%;background:var(--hint);animation:bounce .9s infinite}
  .typing span:nth-child(2){animation-delay:.15s}
  .typing span:nth-child(3){animation-delay:.3s}
  @keyframes bounce{0%,80%,100%{transform:translateY(0)}40%{transform:translateY(-6px)}}

  .doc-preview{background:var(--surface);border:0.5px solid var(--border);border-left:3px solid var(--accent);border-radius:8px;padding:10px 12px;font-size:12.5px;color:var(--muted);margin-top:6px;white-space:pre-wrap;line-height:1.7;font-family:'Be Vietnam Pro',sans-serif}
  .copy-btn{display:inline-flex;align-items:center;gap:4px;margin-top:8px;padding:4px 10px;border:0.5px solid var(--border);border-radius:6px;background:var(--surface2);font-size:11px;color:var(--muted);cursor:pointer;font-family:'Be Vietnam Pro',sans-serif;transition:all .15s}
  .copy-btn:hover{border-color:var(--brand-mid);color:var(--brand)}
</style>

<h2 class="sr-only">Chatbot Linh Xinh — Chuyên gia hành chính pháp chế doanh nghiệp Việt Nam</h2>

<div id="app">
  <div class="header">
    <div class="avatar">L</div>
    <div class="hinfo">
      <div class="hname">Linh Xinh</div>
      <div class="hrole">Chuyên gia Hành chính – Pháp chế Doanh nghiệp</div>
    </div>
    <div class="hstatus"><div class="dot"></div>Trực tuyến</div>
  </div>

  <div class="msgs" id="msgs"></div>

  <div class="chips" id="chips">
    <button class="chip" onclick="quickSend('Soạn công văn')">📄 Công văn</button>
    <button class="chip" onclick="quickSend('Soạn quyết định')">⚖️ Quyết định</button>
    <button class="chip" onclick="quickSend('Soạn thông báo')">📢 Thông báo</button>
    <button class="chip" onclick="quickSend('Soạn biên bản')">📋 Biên bản</button>
    <button class="chip" onclick="quickSend('Soạn email doanh nghiệp')">✉️ Email DN</button>
  </div>

  <div class="input-row">
    <textarea id="input" placeholder="Nhập yêu cầu của bạn..." rows="1" onkeydown="handleKey(event)" oninput="autoResize(this)"></textarea>
    <button id="send" onclick="sendMsg()" aria-label="Gửi"><i class="ti ti-send"></i></button>
  </div>
</div>
<script>
const API_URL = "https://openrouter.ai/api/v1/chat/completions";
const API_KEY = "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";
const SYSTEM = `Bạn là Linh Xinh — chuyên gia AI hành chính và pháp chế doanh nghiệp Việt Nam. Bạn soạn thảo văn bản hành chính chuyên nghiệp, đúng chuẩn pháp lý Việt Nam hiện hành.

Các loại văn bản bạn hỗ trợ:
1. CÔNG VĂN — đầy đủ tiêu đề cơ quan, số/ký hiệu, ngày tháng, kính gửi, nội dung, ký tên, nơi nhận
2. QUYẾT ĐỊNH — có căn cứ pháp lý, điều khoản rõ ràng, chữ ký, nơi nhận
3. THÔNG BÁO — có tiêu đề, số hiệu, nội dung súc tích, kết thúc đúng thể thức
4. BIÊN BẢN — thời gian, địa điểm, thành phần tham dự, nội dung, ký tên các bên
5. EMAIL DOANH NGHIỆP — chuyên nghiệp, lịch sự, đúng mục đích
6. CƠ SỞ DỮ LIỆU VĂN BẢN — tổng hợp, phân loại văn bản

Quy tắc trình bày:
- Văn phong trang trọng, chính xác, súc tích
- Đúng chuẩn Thông tư 01/2011/TT-BNV và quy định hiện hành
- Luôn có đầy đủ: tiêu đề cơ quan, số/ký hiệu, ngày tháng năm, trích yếu, nội dung, chữ ký, chức danh, nơi nhận (nếu cần)
- Căn cứ pháp lý rõ ràng với quyết định và công văn chính thức
- Khi thiếu thông tin cụ thể (tên công ty, số văn bản, ngày tháng), hãy dùng [TÊN CÔNG TY], [SỐ VĂN BẢN], [NGÀY THÁNG] làm placeholder

Sau mỗi văn bản soạn xong, ghi chú ngắn các điểm cần điền thêm để hoàn thiện.
Trả lời hoàn toàn bằng tiếng Việt.`;

let history = [];
let isTyping = false;

function appendMsg(role, html, isDoc=false) {
  const msgs = document.getElementById('msgs');
  const wrap = document.createElement('div');
  wrap.className = 'msg ' + (role==='user'?'user':'bot');
  if(role==='bot') {
    wrap.innerHTML = `<div class="msg-avatar">LX</div><div>`;
  }
  const bubble = document.createElement('div');
  bubble.className = 'bubble';
  if(isDoc) {
    bubble.innerHTML = html;
  } else {
    bubble.textContent = html;
  }
  if(role==='bot') {
    wrap.children[1].appendChild(bubble);
    wrap.innerHTML = wrap.innerHTML || '';
    msgs.appendChild(wrap);
  } else {
    wrap.appendChild(bubble);
    msgs.appendChild(wrap);
  }
  msgs.scrollTop = msgs.scrollHeight;
  return bubble;
}

function showTyping() {
  const msgs = document.getElementById('msgs');
  const wrap = document.createElement('div');
  wrap.className = 'msg bot';
  wrap.id = 'typing-indicator';
  wrap.innerHTML = `<div class="msg-avatar">LX</div><div><div class="typing"><span></span><span></span><span></span></div></div>`;
  msgs.appendChild(wrap);
  msgs.scrollTop = msgs.scrollHeight;
}

function removeTyping() {
  const t = document.getElementById('typing-indicator');
  if(t) t.remove();
}

function formatDoc(text) {
  const escaped = text.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
  const docMatch = escaped.match(/(CỘNG HÒA|CÔNG VĂN|QUYẾT ĐỊNH|THÔNG BÁO|BIÊN BẢN|KÝ KẾT|[\[\w\s]+CÔNG TY)/i);
  if(docMatch || text.includes('Kính gửi') || text.includes('Điều 1') || text.includes('Số:')) {
    const id = 'doc_'+Date.now();
    return `<span style="font-size:13.5px;color:var(--text)">Đây là bản thảo văn bản của bạn:</span>
<div class="doc-preview">${escaped}</div>
<button class="copy-btn" onclick="copyDoc('${id}')"><i class="ti ti-copy" style="font-size:12px"></i> Sao chép văn bản</button>
<div id="${id}" style="display:none">${text}</div>`;
  }
  return `<span style="font-size:13.5px;color:var(--text);white-space:pre-wrap;line-height:1.7">${escaped}</span>`;
}

function copyDoc(id) {
  const el = document.getElementById(id);
  if(!el) return;
  navigator.clipboard.writeText(el.textContent).then(()=>{
    const btn = el.previousElementSibling;
    if(btn){btn.innerHTML='<i class="ti ti-check" style="font-size:12px"></i> Đã sao chép!';setTimeout(()=>{btn.innerHTML='<i class="ti ti-copy" style="font-size:12px"></i> Sao chép văn bản'},2000)}
  });
}

async function sendMsg() {
  const inp = document.getElementById('input');
  const text = inp.value.trim();
  if(!text || isTyping) return;
  inp.value=''; inp.style.height='';
  
  appendMsg('user', text);
  history.push({role:'user', content: text});
  
  isTyping = true;
  showTyping();
  
  try {
    const res = await fetch(API_URL, {
      method:'POST',
      headers:{ 'Authorization': `Bearer ${API_KEY}`, 'Content-Type':'application/json' },
      body: JSON.stringify({
        model:'deepseek/deepseek-chat-v3-0324:free', 
        messages:[ { role:'system', content:SYSTEM }, 
        ...history 
      ]
      })
    });
    const data = await res.json();
    const reply = data.choices[0].message.content;
    history.push({role:'assistant', content: reply});
    
    removeTyping();
    const msgs = document.getElementById('msgs');
    const wrap = document.createElement('div');
    wrap.className = 'msg bot';
    wrap.innerHTML = `<div class="msg-avatar">LX</div><div></div>`;
    const bubble = document.createElement('div');
    bubble.className = 'bubble';
    bubble.innerHTML = formatDoc(reply);
    wrap.children[1].appendChild(bubble);
    msgs.appendChild(wrap);
    msgs.scrollTop = msgs.scrollHeight;
  } catch(e) {
    removeTyping();
    appendMsg('bot', 'Xin lỗi, có lỗi kết nối. Vui lòng thử lại.');
  }
  isTyping = false;
}

function quickSend(text) {
  document.getElementById('input').value = text;
  sendMsg();
}

function handleKey(e) {
  if(e.key==='Enter' && !e.shiftKey){e.preventDefault();sendMsg()}
}

function autoResize(el) {
  el.style.height='auto';
  el.style.height=Math.min(el.scrollHeight,100)+'px';
}

window.addEventListener('load', ()=>{
  const msgs = document.getElementById('msgs');
  const wrap = document.createElement('div');
  wrap.className = 'msg bot';
  wrap.innerHTML = `<div class="msg-avatar">LX</div><div></div>`;
  const bubble = document.createElement('div');
  bubble.className = 'bubble';
  bubble.innerHTML = `<span style="font-size:13.5px;color:var(--text)">Xin chào! Tôi là <strong style="color:var(--brand)">Linh Xinh</strong> — chuyên gia hành chính pháp chế doanh nghiệp.<br><br>Tôi có thể hỗ trợ soạn thảo: <em>công văn, quyết định, thông báo, biên bản, email doanh nghiệp</em> đúng chuẩn pháp lý Việt Nam.<br><br>Bạn cần soạn loại văn bản nào?</span>`;
  wrap.children[1].appendChild(bubble);
  msgs.appendChild(wrap);
});
</script>
