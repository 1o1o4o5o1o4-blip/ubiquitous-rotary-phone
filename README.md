#@title 🚀 Pairly | Thread Board (Clean Edition)
#@markdown 再生ボタンを押すと「板」の一覧を取得します。

import requests
from IPython.display import display, HTML

# --- 設定 ---
REPO = "1o1o4o5o1o4-blip/Odakyu21-" #@param {type:"string"}

def load_pairly_clean():
    # GitHubの公開データ(Issues)を取得。認証不要のクリーンなリクエスト
    url = f"https://api.github.com{REPO}/issues?state=all&sort=created"
    
    try:
        res = requests.get(url, timeout=10)
        res.raise_for_status()
        data = res.json()
        
        # デザイン：2ch風の「板」スタイル
        html = f'''
        <div style="background:#f0f0f0; padding:15px; font-family: sans-serif; border:1px solid #ccc; border-radius:8px;">
            <h2 style="color:#6366f1; border-bottom:3px solid #6366f1; padding-bottom:10px; margin-top:0;">📂 Pairly 掲示板 (2ch Style)</h2>
            
            <div style="margin-bottom:20px; padding:15px; background:#fff; border:2px dashed #6366f1; text-align:center; border-radius:10px;">
                <p style="font-weight:bold; margin-bottom:10px;">自由にスレッドを立てる（画像OK）</p>
                <a href="https://github.com{REPO}/issues/new" target="_blank" style="display:inline-block; padding:12px 30px; background:#6366f1; color:white; text-decoration:none; border-radius:30px; font-weight:bold; box-shadow:0 4px #4f46e5;">📝 新規スレッドを作成</a>
            </div>

            <div id="thread-list">
        '''
        
        if not data:
            html += "<p style='text-align:center; color:#666;'>まだスレッドがありません。</p>"
        else:
            for item in data:
                html += f'''
                <div style="background:white; border:1px solid #ddd; padding:15px; margin-bottom:12px; border-radius:5px; cursor:pointer;" onclick="window.open('{item['html_url']}', '_blank')">
                    <b style="color:#1c1c1c; font-size:18px;">【スレ】{item['title']}</b>
                    <div style="font-size:12px; color:#787c7e; margin:5px 0;">投稿者: u/{item['user']['login']} | 📅 {item['created_at'][:10]}</div>
                    <div style="font-size:14px; color:#444; padding:10px; background:#f9f9f9; border-radius:4px; margin-top:5px;">
                        {item['body'][:100] if item['body'] else '本文なし'}...
                    </div>
                    <div style="font-size:13px; margin-top:10px; color:#6366f1; font-weight:bold;">
                        💬 レス数: {item['comments']} | 🔗 スレッドを開く
                    </div>
                </div>
                '''
        
        html += '</div></div>'
        display(HTML(html))
        
    except Exception as e:
        print("通信エラーが発生しました。時間を置いて再試行してください。")

load_pairly_clean()

