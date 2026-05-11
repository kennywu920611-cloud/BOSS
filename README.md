export default function MillionGoldWaveVIPSystem() {
  const React = window.React;
  const { useState, useEffect } = React;

  const VALID_KEY = "zxcvb168";
  const SESSION_MINUTES = 60;

  const [step, setStep] = useState("login");
  const [keyInput, setKeyInput] = useState("");
  const [role, setRole] = useState("玩家");
  const [expireTime, setExpireTime] = useState(null);
  const [timeLeft, setTimeLeft] = useState(0);
  const [shareLink, setShareLink] = useState("");
  const [capital, setCapital] = useState("2000");
  const [analysis, setAnalysis] = useState(null);
  const [error, setError] = useState("");

  useEffect(() => {
    let timer;

    if (timeLeft > 0) {
      timer = setInterval(() => {
        setTimeLeft((prev) => prev - 1);
      }, 1000);
    }

    if (timeLeft <= 0 && expireTime) {
      resetAll();
    }

    return () => clearInterval(timer);
  }, [timeLeft, expireTime]);

  const randomNumber = (min, max) => {
    return Math.floor(Math.random() * (max - min + 1)) + min;
  };

  const randomFloat = (min, max, decimal = 2) => {
    return (Math.random() * (max - min) + min).toFixed(decimal);
  };

  const generateRoom = () => {
    return String(randomNumber(1, 9999)).padStart(4, "0");
  };

  const generateDeviceId = () => {
    const chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
    let result = "";

    for (let i = 0; i < 14; i++) {
      result += chars.charAt(Math.floor(Math.random() * chars.length));
    }

    return result;
  };

  const generateShareLink = () => {
    const token = Math.random().toString(36).substring(2, 12);
    return `https://million-wave-vip.com/session/${token}`;
  };

  const handleLogin = () => {
    if (keyInput !== VALID_KEY) {
      setError("金鑰錯誤");
      return;
    }

    const expire = Date.now() + SESSION_MINUTES * 60 * 1000;

    setExpireTime(expire);
    setTimeLeft(SESSION_MINUTES * 60);
    setShareLink(generateShareLink());
    setError("");
    setStep("dashboard");
  };

  const generateAnalysis = () => {
    const room1 = generateRoom();
    const room2 = generateRoom();
    const room3 = generateRoom();

    const data = {
      deviceId: generateDeviceId(),
      capital: Number(capital).toLocaleString(),
      bestBet: randomFloat(1, 20),
      bestSpin: randomNumber(50, 300),
      room1,
      room2,
      room3,
      multiMin: randomNumber(300, 1500),
      multiMax: randomNumber(10000, 50000),
      winRate: randomNumber(70, 98),
      refillRate: randomFloat(30, 80, 1),
      bonusRate: randomNumber(40, 90),
      jpRate: randomFloat(1, 20, 2),
      awakenRate: randomFloat(1, 15, 1),
      hot1: generateRoom(),
      hot2: generateRoom(),
      hot3: generateRoom(),
      hot4: generateRoom(),
      hot5: generateRoom(),
      vipExpire: new Date(Date.now() + timeLeft * 1000).toLocaleTimeString(),
      systemTime: new Date().toLocaleString(),
    };

    setAnalysis(data);
  };

  const resetAll = () => {
    setStep("login");
    setKeyInput("");
    setExpireTime(null);
    setTimeLeft(0);
    setAnalysis(null);
    setShareLink("");
  };

  const copyResult = async () => {
    if (!analysis) return;

    const text = `百萬金波賽特選房系統\n裝置識別碼:${analysis.deviceId}\n推薦房號:${analysis.room1} ${analysis.room2} ${analysis.room3}`;

    await navigator.clipboard.writeText(text);

    alert("分析結果已複製");
  };

  const formatTime = (seconds) => {
    const h = Math.floor(seconds / 3600)
      .toString()
      .padStart(2, "0");
    const m = Math.floor((seconds % 3600) / 60)
      .toString()
      .padStart(2, "0");
    const s = Math.floor(seconds % 60)
      .toString()
      .padStart(2, "0");

    return `${h}:${m}:${s}`;
  };

  return (
    <div className="min-h-screen bg-black text-white p-6 bg-[radial-gradient(circle_at_top,rgba(255,215,0,0.15),transparent_40%)]">
      <div className="max-w-5xl mx-auto">
        <div className="text-center mb-8">
          <h1 className="text-5xl font-black text-yellow-400 tracking-widest drop-shadow-lg">
            百萬金波選房系統
          </h1>
          <p className="text-zinc-400 mt-3 text-sm tracking-wider">
            AI 智能科技分析平台｜黑金豪華版
          </p>
        </div>

        {step === "login" && (
          <div className="max-w-md mx-auto bg-zinc-900 border border-yellow-500 rounded-3xl p-8 shadow-2xl">
            <div className="space-y-5">
              <div>
                <label className="text-sm text-zinc-400 mb-2 block">
                  金鑰密碼
                </label>
                <input
                  type="password"
                  value={keyInput}
                  onChange={(e) => setKeyInput(e.target.value)}
                  placeholder="請輸入金鑰"
                  className="w-full p-4 rounded-xl bg-zinc-800 border border-zinc-700 focus:border-yellow-400 outline-none"
                />
              </div>

              <div>
                <label className="text-sm text-zinc-400 mb-2 block">
                  角色選擇
                </label>
                <select
                  value={role}
                  onChange={(e) => setRole(e.target.value)}
                  className="w-full p-4 rounded-xl bg-zinc-800 border border-zinc-700 focus:border-yellow-400 outline-none"
                >
                  <option>玩家</option>
                  <option>代理</option>
                </select>
              </div>

              <div className="bg-yellow-500/10 border border-yellow-500 rounded-xl p-4 text-sm text-yellow-300">
                網址時效：60 分鐘
              </div>

              {error && (
                <div className="bg-red-500/20 border border-red-500 text-red-300 rounded-xl p-3 text-sm">
                  {error}
                </div>
              )}

              <button
                onClick={handleLogin}
                className="w-full bg-yellow-500 hover:bg-yellow-400 text-black font-black py-4 rounded-xl transition-all text-lg"
              >
                進入系統
              </button>
            </div>
          </div>
        )}

        {step === "dashboard" && (
          <div className="space-y-6">
            <div className="grid md:grid-cols-3 gap-4">
              <div className="bg-zinc-900 border border-yellow-500 rounded-2xl p-5">
                <div className="text-zinc-400 text-sm mb-2">角色</div>
                <div className="text-3xl font-black text-yellow-400">{role}</div>
              </div>

              <div className="bg-zinc-900 border border-green-500 rounded-2xl p-5">
                <div className="text-zinc-400 text-sm mb-2">時效會員</div>
                <div className="text-3xl font-black text-green-400">
                  {formatTime(timeLeft)}
                </div>
              </div>

              <div className="bg-zinc-900 border border-cyan-500 rounded-2xl p-5">
                <div className="text-zinc-400 text-sm mb-2">會員等級</div>
                <div className="text-3xl font-black text-cyan-400">VIP</div>
              </div>
            </div>

            <div className="bg-zinc-900 border border-yellow-500 rounded-3xl p-6">
              <h2 className="text-2xl font-black text-yellow-400 mb-5">
                分享網址
              </h2>

              <div className="bg-black border border-zinc-700 rounded-xl p-4 break-all text-green-400 text-sm mb-5">
                {shareLink}
              </div>

              <div className="grid md:grid-cols-2 gap-4 mb-5">
                <div>
                  <label className="text-zinc-400 text-sm mb-2 block">
                    本金輸入
                  </label>
                  <input
                    value={capital}
                    onChange={(e) => setCapital(e.target.value)}
                    className="w-full p-4 rounded-xl bg-black border border-zinc-700 focus:border-yellow-400 outline-none"
                  />
                </div>

                <div>
                  <label className="text-zinc-400 text-sm mb-2 block">
                    裝置識別碼
                  </label>
                  <input
                    value={analysis?.deviceId || generateDeviceId()}
                    readOnly
                    className="w-full p-4 rounded-xl bg-black border border-zinc-700 text-cyan-400"
                  />
                </div>
              </div>

              <button
                onClick={generateAnalysis}
                className="w-full py-4 rounded-xl bg-gradient-to-r from-yellow-500 to-yellow-300 text-black font-black text-xl"
              >
                開始分析
              </button>
            </div>

            {analysis && (
              <div className="bg-zinc-900 border border-yellow-500 rounded-3xl p-8 space-y-6">
                <h2 className="text-3xl font-black text-yellow-400">
                  百萬金波賽特選房系統
                </h2>

                <div className="bg-black rounded-2xl border border-zinc-700 p-5 space-y-3 text-lg">
                  <div>裝置識別碼：{analysis.deviceId}</div>
                  <div>本金：{analysis.capital}</div>
                  <div>最佳投注：{analysis.bestBet}</div>
                  <div>最佳平轉次數：{analysis.bestSpin}</div>
                  <div>
                    推薦房號：{analysis.room1}、{analysis.room2}、
                    {analysis.room3}
                  </div>
                  <div>
                    預估最高爆分倍率：{analysis.multiMin}x -
                    {analysis.multiMax}x
                  </div>
                  <div>系統時間：{analysis.systemTime}</div>
                </div>

                <div>
                  <h3 className="text-2xl font-black text-cyan-400 mb-4">
                    指定房號機率分析
                  </h3>

                  <div className="grid md:grid-cols-5 gap-4">
                    <div className="bg-black border border-zinc-700 rounded-xl p-4 text-center">
                      <div className="text-zinc-400 text-sm">勝利率</div>
                      <div className="text-3xl font-black text-green-400">
                        {analysis.winRate}%
                      </div>
                    </div>

                    <div className="bg-black border border-zinc-700 rounded-xl p-4 text-center">
                      <div className="text-zinc-400 text-sm">補分機率</div>
                      <div className="text-3xl font-black text-green-400">
                        {analysis.refillRate}%
                      </div>
                    </div>

                    <div className="bg-black border border-zinc-700 rounded-xl p-4 text-center">
                      <div className="text-zinc-400 text-sm">免遊機率</div>
                      <div className="text-3xl font-black text-green-400">
                        {analysis.bonusRate}%
                      </div>
                    </div>

                    <div className="bg-black border border-zinc-700 rounded-xl p-4 text-center">
                      <div className="text-zinc-400 text-sm">JP機率</div>
                      <div className="text-3xl font-black text-yellow-400">
                        {analysis.jpRate}%
                      </div>
                    </div>

                    <div className="bg-black border border-zinc-700 rounded-xl p-4 text-center">
                      <div className="text-zinc-400 text-sm">覺醒機率</div>
                      <div className="text-3xl font-black text-red-400">
                        {analysis.awakenRate}%
                      </div>
                    </div>
                  </div>
                </div>

                <div>
                  <h3 className="text-2xl font-black text-yellow-400 mb-4">
                    ★ AI推薦房號 TOP 3
                  </h3>

                  <div className="grid md:grid-cols-3 gap-4">
                    {[analysis.room1, analysis.room2, analysis.room3].map(
                      (room, index) => (
                        <div
                          key={room}
                          className="bg-black border border-yellow-500 rounded-2xl p-5"
                        >
                          <div className="text-5xl font-black text-yellow-400 mb-3">
                            {index + 1}
                          </div>
                          <div className="text-zinc-400 mb-2">推薦房號</div>
                          <div className="text-3xl font-black text-white mb-3">
                            {room}
                          </div>
                          <div className="text-orange-400 mb-3">
                            熱度 🔥🔥🔥🔥🔥
                          </div>
                          <div className="text-green-400 text-sm">
                            預估爆分倍率 {randomNumber(500, 5000)}x -
                            {randomNumber(10000, 50000)}x
                          </div>
                        </div>
                      )
                    )}
                  </div>
                </div>

                <div className="bg-black border border-zinc-700 rounded-2xl p-5 space-y-2">
                  <h3 className="text-xl font-black text-cyan-400 mb-3">
                    其他熱門房號
                  </h3>
                  <div>{analysis.hot1}　熱度 🔥🔥🔥🔥🔥</div>
                  <div>{analysis.hot2}　熱度 🔥🔥🔥🔥</div>
                  <div>{analysis.hot3}　熱度 🔥🔥🔥</div>
                  <div>{analysis.hot4}　熱度 🔥🔥</div>
                  <div>{analysis.hot5}　熱度 🔥</div>
                </div>

                <div className="bg-green-500/10 border border-green-500 rounded-2xl p-5">
                  <div className="text-green-400 text-xl font-black mb-2">
                    系統狀態：系統運行中
                  </div>
                  <div className="text-zinc-300 text-sm">
                    AI引擎運算正常・數據更新中・請放心使用
                  </div>
                </div>

                <div className="bg-red-500/10 border border-red-500 rounded-2xl p-5">
                  <div className="text-red-400 text-xl font-black mb-2">
                    ⚠ 警告
                  </div>
                  <div className="text-zinc-300 text-sm">
                    請確保網頁保持開啟狀態，關閉頁面將導致分析結果失效。
                  </div>
                </div>

                <div className="grid md:grid-cols-4 gap-4">
                  <button className="bg-cyan-500 hover:bg-cyan-400 text-black font-black p-4 rounded-2xl">
                    ↗ 分享連結
                  </button>

                  <button
                    onClick={copyResult}
                    className="bg-yellow-500 hover:bg-yellow-400 text-black font-black p-4 rounded-2xl"
                  >
                    ▣ 複製結果
                  </button>

                  <button className="bg-purple-500 hover:bg-purple-400 text-white font-black p-4 rounded-2xl">
                    👑 冥界高級VIP
                  </button>

                  <button
                    onClick={generateAnalysis}
                    className="bg-green-500 hover:bg-green-400 text-black font-black p-4 rounded-2xl"
                  >
                    ⟳ 重新篩選
                  </button>
                </div>

                <div className="bg-black border border-yellow-500 rounded-2xl p-5 grid md:grid-cols-4 gap-4 text-center">
                  <div>
                    <div className="text-zinc-400 text-sm">會員狀態</div>
                    <div className="text-green-400 text-2xl font-black">
                      已啟用
                    </div>
                  </div>

                  <div>
                    <div className="text-zinc-400 text-sm">剩餘時間</div>
                    <div className="text-yellow-400 text-2xl font-black">
                      {formatTime(timeLeft)}
                    </div>
                  </div>

                  <div>
                    <div className="text-zinc-400 text-sm">會員等級</div>
                    <div className="text-cyan-400 text-2xl font-black">
                      VIP
                    </div>
                  </div>

                  <div>
                    <div className="text-zinc-400 text-sm">到期時間</div>
                    <div className="text-red-400 text-2xl font-black">
                      {analysis.vipExpire}
                    </div>
                  </div>
                </div>
              </div>
            )}
          </div>
        )}
      </div>
    </div>
  );
}
