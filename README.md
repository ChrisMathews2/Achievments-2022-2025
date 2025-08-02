# Achievments-2022-2025
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mayor Wayne Brown's Auckland Achievement Dashboard</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
            background: linear-gradient(135deg, #0a1929 0%, #1e3a5f 100%);
            color: #ffffff;
            min-height: 100vh;
            overflow-x: hidden;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
        }

        header {
            text-align: center;
            padding: 40px 0;
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            margin-bottom: 40px;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
            animation: slideDown 0.8s ease-out;
        }

        @keyframes slideDown {
            from {
                transform: translateY(-50px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        h1 {
            font-size: 3em;
            margin-bottom: 10px;
            background: linear-gradient(45deg, #4fc3f7, #29b6f6);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-shadow: 0 0 30px rgba(79, 195, 247, 0.5);
        }

        .subtitle {
            font-size: 1.2em;
            color: #90caf9;
        }

        .dashboard-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            margin-bottom: 40px;
        }

        .metric-card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            padding: 25px;
            transition: all 0.3s ease;
            cursor: pointer;
            animation: fadeIn 0.8s ease-out;
            position: relative;
            overflow: hidden;
        }

        .metric-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.1), transparent);
            transform: translateX(-100%);
            transition: transform 0.6s;
        }

        .metric-card:hover::before {
            transform: translateX(100%);
        }

        .metric-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(79, 195, 247, 0.3);
            border-color: #4fc3f7;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .metric-value {
            font-size: 2.5em;
            font-weight: bold;
            color: #4fc3f7;
            margin: 10px 0;
        }

        .metric-label {
            color: #90caf9;
            font-size: 0.9em;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .timeline-section {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 30px;
            margin-bottom: 40px;
        }

        .timeline {
            position: relative;
            padding: 20px 0;
        }

        .timeline-item {
            margin-bottom: 30px;
            padding-left: 40px;
            position: relative;
            opacity: 0;
            animation: slideIn 0.6s ease-out forwards;
        }

        .timeline-item:nth-child(1) { animation-delay: 0.1s; }
        .timeline-item:nth-child(2) { animation-delay: 0.2s; }
        .timeline-item:nth-child(3) { animation-delay: 0.3s; }
        .timeline-item:nth-child(4) { animation-delay: 0.4s; }
        .timeline-item:nth-child(5) { animation-delay: 0.5s; }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateX(-30px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .timeline-item::before {
            content: '';
            position: absolute;
            left: 0;
            top: 5px;
            width: 20px;
            height: 20px;
            background: #4fc3f7;
            border-radius: 50%;
            box-shadow: 0 0 20px rgba(79, 195, 247, 0.5);
        }

        .timeline-item::after {
            content: '';
            position: absolute;
            left: 9px;
            top: 25px;
            width: 2px;
            height: calc(100% + 10px);
            background: rgba(79, 195, 247, 0.3);
        }

        .timeline-item:last-child::after {
            display: none;
        }

        .timeline-date {
            color: #4fc3f7;
            font-weight: bold;
            margin-bottom: 5px;
        }

        .timeline-content {
            background: rgba(255, 255, 255, 0.03);
            padding: 15px;
            border-radius: 10px;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .achievements-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 25px;
            margin-top: 40px;
        }

        .achievement-card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            padding: 25px;
            transition: all 0.3s ease;
        }

        .achievement-card:hover {
            transform: scale(1.02);
            box-shadow: 0 10px 30px rgba(79, 195, 247, 0.3);
        }

        .achievement-title {
            color: #4fc3f7;
            font-size: 1.3em;
            margin-bottom: 10px;
            font-weight: bold;
        }

        .tab-container {
            margin-bottom: 40px;
        }

        .tab-buttons {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .tab-button {
            padding: 12px 24px;
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 25px;
            color: #90caf9;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 1em;
        }

        .tab-button:hover {
            background: rgba(79, 195, 247, 0.2);
            border-color: #4fc3f7;
            transform: translateY(-2px);
        }

        .tab-button.active {
            background: #4fc3f7;
            color: #0a1929;
            font-weight: bold;
            box-shadow: 0 5px 20px rgba(79, 195, 247, 0.4);
        }

        .tab-content {
            display: none;
            animation: fadeIn 0.5s ease-out;
        }

        .tab-content.active {
            display: block;
        }

        .progress-container {
            position: relative;
            width: 100%;
            margin-top: 10px;
        }

        .progress-bar {
            width: 100%;
            height: 30px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            overflow: hidden;
            position: relative;
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #4fc3f7, #29b6f6);
            border-radius: 15px;
            transition: width 1s ease-out;
            position: relative;
            overflow: hidden;
        }

        .progress-fill::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
            animation: shimmer 2s infinite;
        }

        @keyframes shimmer {
            0% { transform: translateX(-100%); }
            100% { transform: translateX(100%); }
        }

        .progress-text {
            position: absolute;
            top: 15px;
            left: 0;
            right: 0;
            text-align: center;
            line-height: 1;
            font-weight: bold;
            color: #ffffff;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.8), 0 1px 2px rgba(0, 0, 0, 0.9);
            font-size: 0.85em;
            z-index: 10;
            white-space: nowrap;
            pointer-events: none;
        }

        @media (max-width: 768px) {
            h1 {
                font-size: 2em;
            }
            
            .dashboard-grid {
                grid-template-columns: 1fr;
            }
            
            .achievements-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Mayor Wayne Brown's Auckland Dashboard</h1>
            <p class="subtitle">Tracking Progress on the "Fix Auckland" Platform (2022-2025)</p>
        </header>

        <div class="dashboard-grid">
            <div class="metric-card" onclick="showTab('financial')">
                <div class="metric-label">Budget Deficit Addressed</div>
                <div class="metric-value">$325M</div>
                <div class="metric-label">Resolved through strategic asset sales</div>
            </div>
            
            <div class="metric-card" onclick="showTab('financial')">
                <div class="metric-label">Port Profits (10 Years)</div>
                <div class="metric-value">$1.1B</div>
                <div class="metric-label">Exceeding forecasts by $172M</div>
            </div>
            
            <div class="metric-card" onclick="showTab('savings')">
                <div class="metric-label">Annual Savings Achieved</div>
                <div class="metric-value">$43.2M</div>
                <div class="progress-container">
                    <div class="progress-bar">
                        <div class="progress-fill" style="width: 65%"></div>
                    </div>
                    <div class="progress-text">65% of $66M target</div>
                </div>
            </div>
            
            <div class="metric-card" onclick="showTab('rates')">
                <div class="metric-label">2025 Rate Increase Cap</div>
                <div class="metric-value">6.8%</div>
                <div class="metric-label">Below many peer councils</div>
            </div>
        </div>

        <div class="tab-container">
            <div class="tab-buttons">
                <div class="tab-button active" onclick="showTab('timeline')">Timeline</div>
                <div class="tab-button" onclick="showTab('financial')">Financial Reforms</div>
                <div class="tab-button" onclick="showTab('infrastructure')">Infrastructure</div>
                <div class="tab-button" onclick="showTab('governance')">Governance</div>
                <div class="tab-button" onclick="showTab('rates')">Rate Management</div>
                <div class="tab-button" onclick="showTab('savings')">Efficiency Measures</div>
            </div>

            <div id="timeline" class="tab-content active">
                <div class="timeline-section">
                    <h2 style="margin-bottom: 30px; color: #4fc3f7;">Key Milestones</h2>
                    <div class="timeline">
                        <div class="timeline-item">
                            <div class="timeline-date">Late 2022</div>
                            <div class="timeline-content">
                                <strong>Election Victory & Leadership Changes</strong><br>
                                Elected on "Fix Auckland" platform, immediately replaced CEO and CFO
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="timeline-date">Early 2023</div>
                            <div class="timeline-content">
                                <strong>Budget Crisis Resolution</strong><br>
                                Addressed $300M+ deficit through 7% Auckland Airport share sale ($833M)
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="timeline-date">Mid 2024</div>
                            <div class="timeline-content">
                                <strong>Auckland Future Fund Created</strong><br>
                                Diversified fund projected to generate $40M+ annually by 2025-2026
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="timeline-date">Late 2024</div>
                            <div class="timeline-content">
                                <strong>Major CCO Reform Approved</strong><br>
                                Secured absolute majority for restructuring Auckland Transport and disestablishing Eke Panuku
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="timeline-date">December 2024</div>
                            <div class="timeline-content">
                                <strong>Karanga Plaza Pool Opens</strong><br>
                                $500K harbour swimming facility completed - Mayor swam inaugural laps
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <div id="financial" class="tab-content">
                <div class="achievements-grid">
                    <div class="achievement-card">
                        <div class="achievement-title">🏦 Auckland Future Fund</div>
                        <p>Created diversified investment fund from remaining AIAL shares</p>
                        <ul style="margin-top: 10px; padding-left: 20px;">
                            <li>$40M+ annual returns projected by 2025-2026</li>
                            <li>$20M allocated to legacy community projects</li>
                            <li>Professional management with legislative safeguards</li>
                        </ul>
                    </div>
                    
                    <div class="achievement-card">
                        <div class="achievement-title">🚢 Port Agreement Success</div>
                        <p>Tripartite agreement maintaining public control</p>
                        <ul style="margin-top: 10px; padding-left: 20px;">
                            <li>$1.1B profits over 10 years</li>
                            <li>$110M annual profits by FY27</li>
                            <li>Captain Cook & Marsden Wharves returned for community use</li>
                        </ul>
                    </div>
                    
                    <div class="achievement-card">
                        <div class="achievement-title">💰 Fixed Baseline Budgeting</div>
                        <p>Revolutionary departmental spending controls</p>
                        <ul style="margin-top: 10px; padding-left: 20px;">
                            <li>Departments start at previous year's nominal figure</li>
                            <li>Explicit justification required for increases</li>
                            <li>Millions in operational savings generated</li>
                        </ul>
                    </div>
                    
                    <div class="achievement-card">
                        <div class="achievement-title">📊 Better Value Projects</div>
                        <p>Ten delivery principles for procurement</p>
                        <ul style="margin-top: 10px; padding-left: 20px;">
                            <li>Maximum price caps established</li>
                            <li>Local contractor preference</li>
                            <li>$43.2M saved (65% of annual target)</li>
                        </ul>
                    </div>
                </div>
            </div>

            <div id="infrastructure" class="tab-content">
                <div class="achievements-grid">
                    <div class="achievement-card">
                        <div class="achievement-title">💧 Watercare Transformation</div>
                        <p>Balance sheet separation enabling growth</p>
                        <ul style="margin-top: 10px; padding-left: 20px;">
                            <li>$1.9B additional borrowing capacity</li>
                            <li>Water rate increases reduced from 25.8% to 7.2%</li>
                            <li>$900M saved for households over 4 years</li>
                            <li>Local ownership maintained</li>
                        </ul>
                    </div>
                    
                    <div class="achievement-card">
                        <div class="achievement-title">🌊 Making Space for Water</div>
                        <p>Flood resilience program post-2023 events</p>
                        <ul style="margin-top: 10px; padding-left: 20px;">
                            <li>$200M allocated for stormwater upgrades</li>
                            <li>Property buyouts in high-risk areas</li>
                            <li>Tangible infrastructure improvements</li>
                        </ul>
                    </div>
                    
                    <div class="achievement-card">
                        <div class="achievement-title">🏊 Karanga Plaza Pool</div>
                        <p>Innovative waterfront amenity</p>
                        <ul style="margin-top: 10px; padding-left: 20px;">
                            <li>33-meter saltwater pool with 4 lanes</li>
                            <li>Built for only $500K using existing pontoons</li>
                            <li>Free daytime access for community</li>
                            <li>Jumping platforms included</li>
                        </ul>
                    </div>
                </div>
            </div>

            <div id="governance" class="tab-content">
                <div class="achievements-grid">
                    <div class="achievement-card">
                        <div class="achievement-title">🚌 Auckland Transport Reform</div>
                        <p>Restored Council control over transport</p>
                        <ul style="margin-top: 10px; padding-left: 20px;">
                            <li>Strategic and policy powers returned to Council</li>
                            <li>Local boards given direct road control authority</li>
                            <li>Focus on service reliability over expensive expansions</li>
                        </ul>
                    </div>
                    
                    <div class="achievement-card">
                        <div class="achievement-title">🏢 CCO Restructuring</div>
                        <p>Major organizational overhaul approved</p>
                        <ul style="margin-top: 10px; padding-left: 20px;">
                            <li>Eke Panuku disestablished</li>
                            <li>Functions brought in-house</li>
                            <li>Tātaki Auckland Unlimited reformed</li>
                            <li>Implementation: July 1, 2025</li>
                        </ul>
                    </div>
                    
                    <div class="achievement-card">
                        <div class="achievement-title">👥 Political Leadership</div>
                        <p>Shift from staff-led to elected-led decisions</p>
                        <ul style="margin-top: 10px; padding-left: 20px;">
                            <li>Politically led Ten-Year Plan</li>
                            <li>Elected officials drive major decisions</li>
                            <li>Strong ministerial support secured</li>
                        </ul>
                    </div>
                </div>
            </div>

            <div id="rates" class="tab-content">
                <div class="achievements-grid">
                    <div class="achievement-card">
                        <div class="achievement-title">📉 Rate Increase Caps</div>
                        <p>Below initial proposals and peer councils</p>
                        <div style="margin-top: 15px;">
                            <div style="margin-bottom: 10px;">
                                <strong>2025:</strong> 6.8%
                                <div class="progress-bar">
                                    <div class="progress-fill" style="width: 68%"></div>
                                </div>
                            </div>
                            <div style="margin-bottom: 10px;">
                                <strong>2026:</strong> 5.8%
                                <div class="progress-bar">
                                    <div class="progress-fill" style="width: 58%"></div>
                                </div>
                            </div>
                            <div style="margin-bottom: 10px;">
                                <strong>2027:</strong> 7.9%
                                <div class="progress-bar">
                                    <div class="progress-fill" style="width: 79%"></div>
                                </div>
                            </div>
                            <div>
                                <strong>2028-2034:</strong> 3.5% annual cap
                                <div class="progress-bar">
                                    <div class="progress-fill" style="width: 35%"></div>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="achievement-card">
                        <div class="achievement-title">💵 Household Savings</div>
                        <p>Significant cost relief achieved</p>
                        <ul style="margin-top: 10px; padding-left: 20px;">
                            <li>Weekly increase reduced from $11.79 to $6.38</li>
                            <li>46% reduction in household burden</li>
                            <li>Every $25M saved = 1% rate increase avoided</li>
                        </ul>
                    </div>
                    
                    <div class="achievement-card">
                        <div class="achievement-title">📊 Comparative Performance</div>
                        <p>Auckland vs other NZ cities</p>
                        <ul style="margin-top: 10px; padding-left: 20px;">
                            <li>Auckland: ~7.7% average increase</li>
                            <li>Lower than Christchurch & Wellington double-digit hikes</li>
                            <li>Achieved while maintaining core services</li>
                        </ul>
                    </div>
                </div>
            </div>

            <div id="savings" class="tab-content">
                <div class="achievements-grid">
                    <div class="achievement-card">
                        <div class="achievement-title">💰 Value for Money Programme</div>
                        <p>Systematic efficiency improvements</p>
                        <ul style="margin-top: 10px; padding-left: 20px;">
                            <li>$43.2M saved year-to-date</li>
                            <li>65% of $66M annual target achieved</li>
                            <li>Ongoing monitoring and optimization</li>
                        </ul>
                    </div>
                    
                    <div class="achievement-card">
                        <div class="achievement-title">📋 Ten Delivery Principles</div>
                        <p>New procurement guidelines</p>
                        <ul style="margin-top: 10px; padding-left: 20px;">
                            <li>Thorough problem definition required</li>
                            <li>Affordable design standards</li>
                            <li>Maximum price caps enforced</li>
                            <li>Local contractor preference</li>
                        </ul>
                    </div>
                    
                    <div class="achievement-card">
                        <div class="achievement-title">🎯 Strategic Focus Areas</div>
                        <p>Targeted efficiency measures</p>
                        <ul style="margin-top: 10px; padding-left: 20px;">
                            <li>CCO performance monitoring</li>
                            <li>Departmental spending controls</li>
                            <li>Project cost containment</li>
                            <li>Operational streamlining</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        function showTab(tabName) {
            // Hide all tab contents
            const tabContents = document.querySelectorAll('.tab-content');
            tabContents.forEach(content => {
                content.classList.remove('active');
            });
            
            // Remove active class from all buttons
            const tabButtons = document.querySelectorAll('.tab-button');
            tabButtons.forEach(button => {
                button.classList.remove('active');
            });
            
            // Show selected tab
            document.getElementById(tabName).classList.add('active');
            
            // Add active class to clicked button
            event.target.classList.add('active');
        }

        // Animate progress bars on load
        window.addEventListener('load', () => {
            const progressFills = document.querySelectorAll('.progress-fill');
            progressFills.forEach(fill => {
                const targetWidth = fill.style.width;
                fill.style.width = '0';
                setTimeout(() => {
                    fill.style.width = targetWidth;
                }, 100);
            });
        });

        // Add hover effects to metric cards
        const metricCards = document.querySelectorAll('.metric-card');
        metricCards.forEach(card => {
            card.addEventListener('mouseenter', function() {
                this.style.transform = 'translateY(-5px) scale(1.02)';
            });
            
            card.addEventListener('mouseleave', function() {
                this.style.transform = 'translateY(0) scale(1)';
            });
        });
    </script>
</body>
</html>
