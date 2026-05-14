<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>多点单面动平衡计算器</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #f4f7f6; color: #333; max-width: 600px; margin: 40px auto; padding: 20px; }
        .container { background-color: #fff; padding: 30px; border-radius: 10px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); }
        h2 { text-align: center; color: #2c3e50; margin-bottom: 25px; }
        .input-group { margin-bottom: 15px; display: flex; justify-content: space-between; align-items: center; }
        .input-group label { flex: 1; font-weight: 600; }
        .input-group input, .input-group select { flex: 1; padding: 8px; border: 1px solid #ccc; border-radius: 4px; width: 100px; }
        .section-title { margin-top: 20px; margin-bottom: 10px; color: #3498db; border-bottom: 2px solid #3498db; padding-bottom: 5px; }
        .test-point { display: flex; gap: 10px; margin-bottom: 10px; align-items: center; }
        .test-point span { width: 80px; font-weight: bold; color: #555; }
        button { width: 100%; padding: 12px; background-color: #27ae60; color: white; border: none; border-radius: 5px; font-size: 16px; cursor: pointer; margin-top: 20px; transition: background 0.3s; }
        button:hover { background-color: #219150; }
        #result { margin-top: 25px; padding: 20px; background-color: #e8f6f3; border: 1px solid #a2d9ce; border-radius: 5px; display: none; }
        .result-item { font-size: 18px; margin: 10px 0; color: #16a085; font-weight: bold; }
        .note { font-size: 12px; color: #7f8c8d; margin-top: 10px; }
    </style>
</head>
<body>

<div class="container">
    <h2>⚖️ 多点单面动平衡计算器</h2>
    
    <div class="section-title">基础参数</div>
    <div class="input-group">
        <label for="trialWeight">试重块重量 (克):</label>
        <input type="number" id="trialWeight" placeholder="例如: 50">
    </div>
    <div class="input-group">
        <label for="initialAmp">初始振动振幅:</label>
        <input type="number" id="initialAmp" placeholder="例如: 8.0">
    </div>
    <div class="input-group">
        <label for="pointCount">选择试重角度个数:</label>
        <select id="pointCount" onchange="generateInputs()">
            <option value="2">2点法 (0/90)</option>
            <option value="3">3点法 (0/120/240)</option>
            <option value="4" selected>4点法 (0/90/180/270)</option>
            <option value="5">5点法 (每72度)</option>
            <option value="6">6点法 (每60度)</option>
            <option value="8">8点法 (每45度)</option>
        </select>
    </div>

    <div class="section-title">输入各角度试重后的振幅</div>
    <div id="dynamicInputs">
        <!-- 动态生成的输入框将放在这里 -->
    </div>

    <button onclick="calculateBalance()">开始计算</button>

    <div id="result">
        <div class="result-item">🔧 建议配重重量: <span id="resWeight">0</span> 克</div>
        <div class="result-item">📍 配重安装角度: <span id="resAngle">0</span>°</div>
        <div class="note">
            * 配重角度以0°为基准，与试重方向一致。<br>
            * 2点法默认试重位置为 0°, 90°。
        </div>
    </div>
</div>

<script>
    // 页面加载时生成默认的4个输入框
    window.onload = generateInputs;

    function generateInputs() {
        const count = parseInt(document.getElementById('pointCount').value);
        const container = document.getElementById('dynamicInputs');
        container.innerHTML = ''; // 清空旧输入框

        for (let i = 0; i < count; i++) {
            let angle;
            if (count === 2) {
                // 2点法固定为 0度和90度
                angle = i * 90;
            } else if (count === 3) {
                // 3点法固定为 0, 120, 240
                angle = i * 120;
            } else {
                // 其他点法均匀分布
                angle = Math.round((360 / count) * i);
            }

            const div = document.createElement('div');
            div.className = 'test-point';
            div.innerHTML = `
                <span>${angle}° 位置:</span>
                <input type="number" class="amp-input" data-angle="${angle}" placeholder="输入振幅值">
            `;
            container.appendChild(div);
        }
    }

    function calculateBalance() {
        try {
            const P = parseFloat(document.getElementById('trialWeight').value);
            const A0 = parseFloat(document.getElementById('initialAmp').value);
            const count = parseInt(document.getElementById('pointCount').value);
            const inputs = document.querySelectorAll('.amp-input');

            // 基础校验
            if (isNaN(P) || isNaN(A0) || A0 === 0) {
                alert("请正确填写试重重量和初始振幅（不能为0）！");
                return;
            }

            let angles = [];
            let amps = [];
            let allFilled = true;

            inputs.forEach(input => {
                const val = parseFloat(input.value);
                if (isNaN(val)) allFilled = false;
                angles.push(parseFloat(input.getAttribute('data-angle')));
                amps.push(val);
            });

            if (!allFilled) {
                alert("请完整填写所有角度的振幅数据！");
                return;
            }

            let rawAngleDeg; // 原始不平衡点的角度
            let A_orig_calc; // 计算出的原始不平衡矢量模长

            // --- 2点法计算逻辑 (试重位置必须相差90度) ---
            if (count === 2) {
                const A_0 = amps[0];   // 0度试重后的振幅
                const A_90 = amps[1];  // 90度试重后的振幅
                
                // 根据余弦定理推导出的正交分量公式
                const Ax_amp = (Math.pow(A_90, 2) - Math.pow(A_0, 2)) / (2 * A0);
                const Ay_amp = (Math.pow(A_0, 2) + Math.pow(A_90, 2) - 2 * Math.pow(A0, 2)) / (2 * A0);

                A_orig_calc = Math.sqrt(Ax_amp * Ax_amp + Ay_amp * Ay_amp);
                rawAngleDeg = Math.atan2(Ay_amp, Ax_amp) * (180 / Math.PI);
            }
            // --- 3点法计算逻辑 ---
            else if (count === 3) {
                const A_0 = amps[0];
                const A_120 = amps[1];
                const A_240 = amps[2];

                const Ax_amp = (2 * A_0 - A_120 - A_240) / 3;
                const Ay_amp = (A_240 - A_120) / Math.sqrt(3);

                A_orig_calc = Math.sqrt(Ax_amp * Ax_amp + Ay_amp * Ay_amp);
                rawAngleDeg = Math.atan2(Ay_amp, Ax_amp) * (180 / Math.PI);
            } 
            // --- 4点及以上 (多点最小二乘拟合) ---
            else {
                let sumCos = 0, sumSin = 0, sumAmpCos = 0, sumAmpSin = 0;
                
                for (let i = 0; i < count; i++) {
                    const rad = angles[i] * Math.PI / 180;
                    const cos = Math.cos(rad);
                    const sin = Math.sin(rad);
                    sumCos += cos * cos;
                    sumSin += sin * sin;
                    sumAmpCos += amps[i] * cos;
                    sumAmpSin += amps[i] * sin;
                }

                const Ax_amp = (2 * sumAmpCos) / count;
                const Ay_amp = (2 * sumAmpSin) / count;

                A_orig_calc = Math.sqrt(Ax_amp * Ax_amp + Ay_amp * Ay_amp);
                rawAngleDeg = Math.atan2(Ay_amp, Ax_amp) * (180 / Math.PI);
            }

            if (A_orig_calc === 0) {
                alert("计算异常：试重后的振幅数据可能存在冲突，请检查输入！");
                return;
            }

            // 计算最终配重重量 (比例关系)
            let finalWeight = (A0 / A_orig_calc) * P;
            finalWeight = finalWeight.toFixed(2);

            // 标准化原始角度到 0-360
            if (rawAngleDeg < 0) rawAngleDeg += 360;

            // 配重加在原始不平衡点的对面（相差180度）
            let balanceAngle = rawAngleDeg + 180;
            if (balanceAngle >= 360) balanceAngle -= 360;
            balanceAngle = balanceAngle.toFixed(1);

            // 显示结果
            document.getElementById('resWeight').innerText = finalWeight;
            document.getElementById('resAngle').innerText = balanceAngle;
            document.getElementById('result').style.display = 'block';

        } catch (e) {
            alert("计算出错，请检查输入数据。");
            console.error(e);
        }
    }
</script>

</body>
</html>
