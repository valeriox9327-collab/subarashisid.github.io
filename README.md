# subarashisid.github.io
Sid's personal site for testing use

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MACM Course List 26-27 Term1</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Segoe UI', 'Helvetica Neue', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }
        .container { max-width: 1600px; margin: 0 auto; }
        h1 {
            text-align: center; color: white; margin-bottom: 10px;
            font-size: 2.2em; text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }
        .subtitle {
            text-align: center; color: rgba(255,255,255,0.9);
            margin-bottom: 30px; font-size: 1.1em;
        }
        .legend {
            display: flex; justify-content: center; gap: 25px;
            margin-bottom: 25px; flex-wrap: wrap;
        }
        .legend-item {
            display: flex; align-items: center; gap: 8px;
            background: rgba(255,255,255,0.15); padding: 8px 16px;
            border-radius: 20px; color: white; font-size: 0.95em;
        }
        .legend-color {
            width: 20px; height: 20px; border-radius: 4px;
            border: 2px solid rgba(255,255,255,0.5);
        }
        .legend-color.required { background: #FF6B6B; }
        .legend-color.elective1 { background: #4ECDC4; }
        .legend-color.special { background: #FFE66D; }
        .calendar-wrapper {
            background: white; border-radius: 20px; padding: 25px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3); margin-bottom: 25px;
        }
        .calendar-grid {
            display: grid;
            grid-template-columns: 100px repeat(6, 1fr);
            gap: 2px; background: #e0e0e0;
            border-radius: 12px; overflow: hidden;
        }
        .time-header, .day-header {
            background: #4a5568; color: white;
            padding: 14px 8px; text-align: center;
            font-weight: 600; font-size: 0.95em;
        }
        .time-header { background: #2d3748; }
        .time-slot {
            background: #f7fafc; padding: 12px 6px;
            text-align: center; font-size: 0.82em;
            color: #4a5568; font-weight: 500;
            display: flex; align-items: center; justify-content: center;
        }
        .slot {
            background: white; min-height: 100px; padding: 8px;
            position: relative; transition: all 0.3s ease;
            cursor: pointer;
        }
        .slot:hover {
            transform: scale(1.02); z-index: 10;
            box-shadow: 0 5px 20px rgba(0,0,0,0.15);
        }
        .slot.active { background: #e6fffa; }
        .course-block {
            padding: 5px 8px; border-radius: 6px;
            margin-bottom: 5px; font-size: 0.72em;
            font-weight: 600; cursor: pointer;
            transition: all 0.3s ease;
            position: relative; overflow: hidden;
            line-height: 1.3;
        }
        .course-block:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.2);
        }
        .course-block.required { background: #FF6B6B; color: white; }
        .course-block.elective1 { background: #4ECDC4; color: white; }
        .course-block.special { background: #FFE66D; color: #333; }
        .slot-count {
            position: absolute; top: 5px; right: 8px;
            background: rgba(0,0,0,0.7); color: white;
            width: 24px; height: 24px; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-size: 0.8em; font-weight: 700;
        }
        .detail-panel {
            background: white; border-radius: 20px; padding: 25px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3); min-height: 200px;
        }
        .detail-header {
            display: flex; align-items: center; gap: 15px;
            margin-bottom: 20px; padding-bottom: 15px;
            border-bottom: 2px solid #e2e8f0; flex-wrap: wrap;
        }
        .detail-time-badge {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white; padding: 10px 20px; border-radius: 12px;
            font-size: 1.2em; font-weight: 700;
        }
        .detail-count {
            font-size: 1.1em; color: #4a5568; font-weight: 600;
        }
        .detail-count span { color: #e53e3e; font-size: 1.3em; }
        .course-list { display: grid; gap: 12px; }
        .course-card {
            display: flex; gap: 15px; padding: 15px 20px;
            border-radius: 12px; border-left: 5px solid;
            background: #f7fafc; transition: all 0.3s ease;
        }
        .course-card:hover {
            transform: translateX(5px);
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }
        .course-card.required { border-left-color: #FF6B6B; }
        .course-card.elective1 { border-left-color: #4ECDC4; }
        .course-card.special { border-left-color: #d4a017; }
        .course-card-number {
            width: 36px; height: 36px; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-weight: 700; color: white; font-size: 0.95em; flex-shrink: 0;
        }
        .course-card.required .course-card-number { background: #FF6B6B; }
        .course-card.elective1 .course-card-number { background: #4ECDC4; }
        .course-card.special .course-card-number { background: #d4a017; }
        .course-card-info { flex: 1; }
        .course-card-title {
            font-size: 1.15em; font-weight: 700;
            color: #2d3748; margin-bottom: 6px;
        }
        .course-card-title .zh {
            font-size: 0.9em; color: #4a5568; font-weight: 500;
            display: block; margin-top: 3px;
        }
        .course-card-meta {
            display: flex; flex-wrap: wrap; gap: 15px;
            font-size: 0.9em; color: #718096;
        }
        .course-card-meta span { display: flex; align-items: center; gap: 5px; }
        .empty-state {
            text-align: center; padding: 60px 20px; color: #a0aec0;
        }
        .empty-state-icon { font-size: 4em; margin-bottom: 15px; }
        .empty-state-text { font-size: 1.2em; }
        .type-badge {
            display: inline-block; padding: 3px 10px;
            border-radius: 12px; font-size: 0.75em;
            font-weight: 600; margin-left: 10px;
        }
        .type-badge.required { background: #fed7d7; color: #c53030; }
        .type-badge.elective1 { background: #b2f5ea; color: #234e52; }
        .type-badge.special { background: #fefcbf; color: #744210; }
    </style>
<base target="_blank">
</head>
<body>
    <div class="container">
        <h1>MACM Course List 26-27 Term1</h1>
        <p class="subtitle">Click a time slot to view course details (Bilingual: EN / 繁體中文)</p>

        <div class="legend">
            <div class="legend-item">
                <div class="legend-color required"></div>
                <span>Required Course 必修課</span>
            </div>
            <div class="legend-item">
                <div class="legend-color elective1"></div>
                <span>Elective 選修課</span>
            </div>
            <div class="legend-item">
                <div class="legend-color special"></div>
                <span>Special Elective 專業選修</span>
            </div>
        </div>

        <div class="calendar-wrapper">
            <div class="calendar-grid" id="calendarGrid"></div>
        </div>

        <div class="detail-panel" id="detailPanel">
            <div class="empty-state">
                <div class="empty-state-icon">📅</div>
                <div class="empty-state-text">Click a time slot above to view course details</div>
            </div>
        </div>
    </div>

    <script>
        // ==================== Course Type Definitions ====================
        // Only Required and Elective1 are explicitly defined.
        // ALL other courses in the timetable are Special Elective.
        const REQUIRED_CODES = ['CULS5313', 'CULS5301'];
        const ELECTIVE1_CODES = ['CULS5317', 'CULS5401', 'CULS5415'];

        function getCourseType(classCode) {
            const code = classCode.replace(/[^A-Z0-9]/g, '').substring(0, 8);
            for (const prefix of REQUIRED_CODES) {
                if (code.startsWith(prefix)) {
                    return { name: 'Required 必修', className: 'required', key: 'required' };
                }
            }
            for (const prefix of ELECTIVE1_CODES) {
                if (code.startsWith(prefix)) {
                    return { name: 'Elective 選修', className: 'elective1', key: 'elective1' };
                }
            }
            // Everything else in the timetable is Special Elective
            return { name: 'Special Elective 專業選修', className: 'special', key: 'special' };
        }

        // ==================== Course Data (Merged Sections) ====================
        const courses = [
            { code: 'CULS5202', name: 'Global City Cultures', nameZh: '全球城市文化', period: 'We 02:30PM - 05:15PM', room: 'YIA_404', prof: 'Professor Fernando IV Piccio GONZAGA', quota: '30', component: 'LEC' },
            { code: 'CULS5204', name: 'Cultural Studies in Film & Video', nameZh: '文化研究中的電影與錄像', period: 'We 06:45PM - 09:30PM', room: 'HYS_G01', prof: 'Professor TAN Jia', quota: '45', component: 'LEC' },
            { code: 'CULS5209A', name: 'Special Topics in Intercultural Studies (A)', nameZh: '文化研究專題', period: 'We 06:45PM - 09:30PM', room: 'SB_239', prof: 'Staff', quota: '40', component: 'LEC' },
            { code: 'CULS5209B', name: 'Special Topics in Intercultural Studies (B)', nameZh: '文化研究專題', period: 'Th 06:45PM - 09:30PM', room: 'CKB_122', prof: 'Dr. Stephanie Ann DE BOER', quota: '40', component: 'LEC' },
            { code: 'CULS5212', name: "Globalization & Politics of Representation", nameZh: '全球化與再現政治', period: 'Tu 06:45PM - 09:30PM', room: 'ELB_207', prof: 'Professor PARK Sae Him', quota: '40', component: 'LEC' },
            { code: 'CULS5214', name: "Politics of Cultural Identities", nameZh: '文化身份的政治', period: 'Th 02:30PM - 05:15PM', room: 'FYB_401', prof: 'Dr. CHIENG Wei Shieng', quota: '40', component: 'LEC' },
            { code: 'CULS5227', name: 'Fandom & Participatory Culture', nameZh: '粉絲與參與式文化', period: 'Fr 06:45PM - 09:30PM', room: 'ELB_303', prof: 'Dr. LI Mei Ting', quota: '45', component: 'LEC' },
            { code: 'CULS5301', name: 'Concepts of Contemporary Culture', nameZh: '當代文化概念', period: 'We 06:45PM - 09:30PM', room: 'LSK_LT4 / LSK_206 / LSK_208 / LSK_210', prof: 'Dr. LI Mei Ting', quota: '99 (TUT: 30/35/40)', component: 'LEC + TUT' },
            { code: 'CULS5303', name: 'Cultural Management & Arts Administration', nameZh: '文化管理與藝術行政', period: 'Mo 02:30PM - 05:15PM', room: 'LSK_212', prof: 'Professor LIM Kok Wai Benny', quota: '40', component: 'LEC' },
            { code: 'CULS5307', name: 'Visual Arts Management', nameZh: '視覺藝術管理', period: 'Mo 06:45PM - 09:30PM', room: 'HYS_G01', prof: 'Professor LEE Yongwoo', quota: '40', component: 'LEC' },
            { code: 'CULS5308', name: 'Performing Arts Management', nameZh: '表演藝術管理', period: 'Th 06:45PM - 09:30PM', room: 'CKB_UG03', prof: 'Professor LIM Kok Wai Benny', quota: '40', component: 'LEC' },
            { code: 'CULS5320A', name: 'Special Topics in Cultural Management I', nameZh: '文化管理研究專題 I', period: 'Tu 06:45PM - 09:30PM', room: 'CKB_123', prof: 'Dr. HUANG Shan', quota: '30', component: 'LEC' },
            { code: 'CULS5326', name: 'Cultural Venues Management', nameZh: '文化場地管理', period: 'Tu 06:45PM - 09:30PM', room: 'FYB_UG02', prof: 'Professor LIM Kok Wai Benny', quota: '40', component: 'LEC' },
            { code: 'CULS5329', name: 'Film Production & Presentation', nameZh: '電影製作與展現', period: 'We 10:30AM - 01:30PM', room: 'KKB_310', prof: 'Dr. LI Tiecheng', quota: '20', component: 'LEC' },
            { code: 'CULS5331A', name: 'Seminars in Cultural Management', nameZh: '文化管理研究研討', period: 'Sa 10:30AM - 01:15PM', room: 'WMY_408', prof: 'Professor YU Kwok Lit', quota: '50', component: 'LEC' },
            { code: 'CULS5333', name: 'Art & Technology: Theory & Practice', nameZh: '藝術與科技：理論與實踐', period: 'We 02:30PM - 05:15PM', room: 'LSK_206', prof: 'Professor WONG Ashley Lee', quota: '40', component: 'LEC' },
            { code: 'CULS5334', name: 'City and Cultural Development', nameZh: '城市與文化發展', period: 'Tu 02:30PM - 05:15PM', room: 'ELB_206', prof: 'Staff', quota: '40', component: 'LEC' },
            { code: 'CULS5412', name: 'Visual Research Methods', nameZh: '視覺研究方法', period: 'Tu 06:45PM - 09:30PM', room: 'HYS_G01', prof: 'Dr. Stephanie Ann DE BOER', quota: '40', component: 'LEC' },
            { code: 'CULS5413', name: 'User-Generated Content & Digital Culture', nameZh: '用戶創造内容與數位文化', period: 'Th 06:45PM - 09:30PM', room: 'TBA', prof: 'Professor CHUNG Pei Chi', quota: '50', component: 'LEC' }
        ];

        // ==================== Time Slot Parsing ====================
        const dayMap = {
            'Mo': 'Mon', 'Tu': 'Tue', 'We': 'Wed', 'Th': 'Thu', 'Fr': 'Fri', 'Sa': 'Sat', 'Su': 'Sun'
        };

        const dayOrder = ['Mo', 'Tu', 'We', 'Th', 'Fr', 'Sa'];
        const timeSlots = [
            '10:30AM - 01:15PM',
            '10:30AM - 01:30PM',
            '02:30PM - 05:15PM', 
            '06:45PM - 09:30PM'
        ];

        const slotMap = {};
        courses.forEach(course => {
            const match = course.period.match(/^([A-Za-z]+)\s+(.+)$/);
            if (!match) return;
            const [, dayCode, timeStr] = match;
            const key = `${dayCode}|${timeStr}`;
            if (!slotMap[key]) slotMap[key] = [];
            slotMap[key].push(course);
        });

        // ==================== Generate Calendar ====================
        function generateCalendar() {
            const grid = document.getElementById('calendarGrid');

            const corner = document.createElement('div');
            corner.className = 'time-header';
            corner.textContent = 'Time / Day';
            grid.appendChild(corner);

            dayOrder.forEach(day => {
                const header = document.createElement('div');
                header.className = 'day-header';
                header.textContent = dayMap[day];
                grid.appendChild(header);
            });

            timeSlots.forEach(time => {
                const timeLabel = document.createElement('div');
                timeLabel.className = 'time-slot';
                timeLabel.textContent = time;
                grid.appendChild(timeLabel);

                dayOrder.forEach(day => {
                    const key = `${day}|${time}`;
                    const slotCourses = slotMap[key] || [];
                    const slot = document.createElement('div');
                    slot.className = 'slot';
                    slot.dataset.key = key;
                    slot.dataset.day = day;
                    slot.dataset.time = time;

                    if (slotCourses.length > 0) {
                        const count = document.createElement('div');
                        count.className = 'slot-count';
                        count.textContent = slotCourses.length;
                        slot.appendChild(count);

                        slotCourses.slice(0, 3).forEach(course => {
                            const type = getCourseType(course.code);
                            const block = document.createElement('div');
                            block.className = `course-block ${type.className}`;
                            block.innerHTML = `
                                <div style="font-size:0.7em;opacity:0.9;">${course.code}</div>
                                <div>${course.name}</div>
                            `;
                            slot.appendChild(block);
                        });

                        if (slotCourses.length > 3) {
                            const more = document.createElement('div');
                            more.style.cssText = 'font-size:0.75em;color:#718096;text-align:center;margin-top:3px;';
                            more.textContent = `+${slotCourses.length - 3} more`;
                            slot.appendChild(more);
                        }

                        slot.addEventListener('click', () => showDetails(key, slotCourses));
                    } else {
                        slot.style.background = '#f7fafc';
                    }

                    grid.appendChild(slot);
                });
            });
        }

        // ==================== Show Details ====================
        let activeSlot = null;

        function showDetails(key, slotCourses) {
            document.querySelectorAll('.slot').forEach(s => s.classList.remove('active'));
            const currentSlot = document.querySelector(`[data-key="${key}"]`);
            if (currentSlot) currentSlot.classList.add('active');
            activeSlot = key;

            const [dayCode, time] = key.split('|');
            const dayName = dayMap[dayCode];

            const panel = document.getElementById('detailPanel');

            const typeCount = { required: 0, elective1: 0, special: 0 };
            slotCourses.forEach(c => {
                const t = getCourseType(c.code);
                typeCount[t.key] = (typeCount[t.key] || 0) + 1;
            });

            let typeSummary = '';
            if (typeCount.required > 0) typeSummary += `<span class="type-badge required">Required 必修 ${typeCount.required}</span>`;
            if (typeCount.elective1 > 0) typeSummary += `<span class="type-badge elective1">Elective 選修 ${typeCount.elective1}</span>`;
            if (typeCount.special > 0) typeSummary += `<span class="type-badge special">Special 專業選修 ${typeCount.special}</span>`;

            let html = `
                <div class="detail-header">
                    <div class="detail-time-badge">${dayName} ${time}</div>
                    <div class="detail-count">${slotCourses.length} Course(s) in this slot ${typeSummary}</div>
                </div>
                <div class="course-list">
            `;

            slotCourses.forEach((course, index) => {
                const type = getCourseType(course.code);
                html += `
                    <div class="course-card ${type.className}">
                        <div class="course-card-number">${index + 1}</div>
                        <div class="course-card-info">
                            <div class="course-card-title">
                                ${course.name}
                                <span class="type-badge ${type.className}">${type.name}</span>
                                <span class="zh">${course.nameZh}</span>
                            </div>
                            <div class="course-card-meta">
                                <span>📋 ${course.code}</span>
                                <span>👤 ${course.prof}</span>
                                <span>🏢 ${course.room}</span>
                                <span>👥 Quota 名額: ${course.quota}</span>
                                <span>📝 ${course.component}</span>
                            </div>
                        </div>
                    </div>
                `;
            });

            html += '</div>';
            panel.innerHTML = html;
            panel.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
        }

        document.addEventListener('DOMContentLoaded', () => {
            generateCalendar();
        });
    </script>
</body>
</html>
