<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chemistry for Health: Interactive Survey Results</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Warm Neutrals -->
    <!-- Application Structure Plan: A thematic, single-scroll SPA designed as a learning journey. It starts with high-level insights, moves to an interactive data explorer where users can switch between symptom visualizations, provides foundational chemistry concepts, and ends with a summary. This narrative structure is more engaging for students than a static report and facilitates understanding by linking abstract concepts to tangible data. -->
    <!-- Visualization & Content Choices: Report Info: Symptom frequency data -> Goal: Compare response frequencies for each symptom -> Viz: Interactive Horizontal Bar Chart (Chart.js/Canvas) -> Interaction: Buttons to select the active symptom, triggering chart and text updates -> Justification: Bar charts are excellent for comparing categorical data. The interaction directly links a specific symptom (the data) to its chemical explanation (the lesson), reinforcing the learning objective. No SVG/Mermaid used. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #FDFBF8;
            color: #3D352F;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 350px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 350px;
                max-height: 400px;
            }
        }
        .active-btn {
            background-color: #3B82F6 !important;
            color: #FFFFFF !important;
            box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
        }
    </style>
</head>
<body class="antialiased">

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">

        <header class="text-center mb-16">
            <h1 class="text-4xl md:text-5xl font-bold text-blue-600 tracking-tight">Chemistry for Health</h1>
            <p class="mt-4 text-lg md:text-xl text-gray-600 max-w-3xl mx-auto">An interactive look at how acids and bases affect our daily well-being, based on a survey of 28 participants.</p>
        </header>

        <main>
            <section id="highlights" class="mb-16">
                <h2 class="text-3xl font-bold text-center mb-8">Preliminary Conclusions</h2>
                <div class="grid md:grid-cols-2 gap-8">
                    <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-200">
                        <h3 class="font-bold text-xl mb-3 text-blue-700">High Prevalence of Symptoms</h3>
                        <p class="text-gray-700">The survey data reveals a high prevalence of chronic digestive symptoms. A majority of participants experience acid-related discomfort, such as heartburn, at least <span class="font-bold text-blue-600">2 to 3 days per week</span>. This suggests that managing pH balance is a recurring health challenge for many.</p>
                    </div>
                    <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-200">
                        <h3 class="font-bold text-xl mb-3 text-blue-700">Significant Lifestyle Impact</h3>
                        <p class="text-gray-700">The most compelling finding is the impact on lifestyle. Many respondents avoid certain foods or drinks <span class="font-bold text-blue-600">4 to 7 days per week</span>, actively managing their diet to neutralize or avoid triggering excess stomach acid. This highlights a direct link between internal chemistry and daily choices.</p>
                    </div>
                </div>
            </section>

            <section id="interactive-explorer" class="bg-white p-6 sm:p-8 rounded-2xl shadow-md border border-gray-200 mb-16">
                <h2 class="text-3xl font-bold text-center mb-2">Interactive Data Explorer</h2>
                <p class="text-center text-gray-600 mb-8">Select a symptom to visualize the survey results and see its connection to chemistry.</p>
                
                <div id="symptom-selector" class="flex flex-wrap justify-center gap-2 sm:gap-4 mb-8">
                    <button data-symptom="burningSensation" class="symptom-btn text-sm sm:text-base px-4 py-2 bg-blue-100 text-blue-800 rounded-full font-medium hover:bg-blue-200 transition-colors">🔥 Burning Sensation</button>
                    <button data-symptom="sourTaste" class="symptom-btn text-sm sm:text-base px-4 py-2 bg-blue-100 text-blue-800 rounded-full font-medium hover:bg-blue-200 transition-colors">🍋 Sour/Bitter Taste</button>
                    <button data-symptom="sleepDifficulty" class="symptom-btn text-sm sm:text-base px-4 py-2 bg-blue-100 text-blue-800 rounded-full font-medium hover:bg-blue-200 transition-colors">😴 Sleep Difficulty</button>
                    <button data-symptom="avoidFoods" class="symptom-btn text-sm sm:text-base px-4 py-2 bg-blue-100 text-blue-800 rounded-full font-medium hover:bg-blue-200 transition-colors">🥗 Avoiding Foods</button>
                </div>

                <div class="grid lg:grid-cols-5 gap-8 items-center">
                    <div class="lg:col-span-3">
                        <div class="chart-container">
                            <canvas id="symptomChart"></canvas>
                        </div>
                    </div>
                    <div id="explanation-box" class="lg:col-span-2 bg-blue-50 p-6 rounded-lg border-l-4 border-blue-500">
                        <h3 id="explanation-title" class="text-xl font-bold text-blue-800 mb-2"></h3>
                        <p id="explanation-text" class="text-gray-800"></p>
                    </div>
                </div>
            </section>

            <section id="chemistry-connection" class="text-center mb-16">
                <h2 class="text-3xl font-bold text-center mb-4">The Chemistry in Action</h2>
                <p class="text-center text-gray-600 mb-8 max-w-2xl mx-auto">These symptoms are real-world examples of acids and bases at work in our bodies. The key is maintaining pH balance.</p>
                <div class="bg-white p-6 sm:p-8 rounded-2xl shadow-sm border border-gray-200 max-w-4xl mx-auto">
                    <h3 class="font-bold text-xl mb-4">Stomach Acid & pH</h3>
                    <div class="flex flex-col md:flex-row items-center justify-center gap-8">
                         <div class="text-left p-4 rounded-lg bg-gray-50 flex-1">
                            <p class="font-semibold text-lg text-red-600">The Problem: Excess Acid (Low pH)</p>
                            <p>Your stomach naturally produces <span class="font-bold">Hydrochloric Acid (HCl)</span>, a strong acid with a very low pH (1.5-3.5). This is essential for digestion. However, when this acid moves into the esophagus, which has a higher pH (around 7), it causes the burning sensation known as heartburn.</p>
                         </div>
                         <div class="text-left p-4 rounded-lg bg-gray-50 flex-1">
                            <p class="font-semibold text-lg text-green-600">The Solution: Neutralization (Higher pH)</p>
                            <p>Antacids are <span class="font-bold">bases</span> (like Calcium Carbonate, CaCO₃). When you take one, a classic acid-base neutralization reaction occurs, producing salt and water. This raises the stomach's pH, providing relief from the acid's effects.</p>
                         </div>
                    </div>
                    <div class="mt-6 text-lg font-mono bg-gray-800 text-white p-4 rounded-lg text-center">
                        HCl (Acid) + Base → H₂O (Water) + Salt
                    </div>
                </div>
            </section>

        </main>

        <footer class="text-center mt-16 border-t pt-8">
            <p class="text-gray-500">This interactive report translates the "Chemistry for Health" survey data into an explorable format, connecting real-world health to the principles of acids and bases.</p>
        </footer>

    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const surveyData = {
                burningSensation: {
                    label: 'Burning Sensation (Heartburn)',
                    data: [4, 7, 13, 4],
                    title: '🔥 Frequency of Heartburn',
                    explanation: 'This burning feeling is caused by Hydrochloric Acid (HCl), a very strong acid, moving from the low-pH stomach into the higher-pH esophagus. This is a classic example of an acid irritating tissues not designed to handle it.'
                },
                sourTaste: {
                    label: 'Sour or Bitter Taste',
                    data: [6, 8, 8, 6],
                    title: '🍋 Frequency of Sour/Bitter Taste',
                    explanation: 'The sour taste is a direct result of stomach acid (HCl) reaching the mouth. This symptom, known as acid regurgitation, is a clear sign of a chemical imbalance where stomach contents move upwards.'
                },
                sleepDifficulty: {
                    label: 'Difficulty Sleeping',
                    data: [6, 7, 12, 3],
                    title: '😴 Frequency of Sleep Difficulty',
                    explanation: 'Acid reflux often worsens when lying down, allowing stomach acid to flow more easily into the esophagus. This chemical irritation can disrupt sleep, showing how internal pH balance directly affects overall well-being and quality of life.'
                },
                avoidFoods: {
                    label: 'Avoiding Foods/Beverages',
                    data: [3, 5, 8, 12],
                    title: '🥗 Frequency of Avoiding Foods',
                    explanation: 'Many people instinctively manage their symptoms by avoiding acidic or spicy foods. This is a behavioral form of pH management—an attempt to prevent the stomach from producing excess acid that could cause discomfort.'
                }
            };

            const ctx = document.getElementById('symptomChart').getContext('2d');
            let symptomChart;

            const chartOptions = {
                indexAxis: 'y',
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        display: false
                    },
                    tooltip: {
                        callbacks: {
                            label: function(context) {
                                let label = context.dataset.label || '';
                                if (label) {
                                    label += ': ';
                                }
                                if (context.parsed.x !== null) {
                                    label += context.parsed.x + ' responses';
                                }
                                return label;
                            }
                        }
                    }
                },
                scales: {
                    x: {
                        beginAtZero: true,
                        title: {
                            display: true,
                            text: 'Number of Respondents'
                        },
                         grid: {
                            display: true,
                            color: '#E5E7EB'
                        }
                    },
                    y: {
                         grid: {
                            display: false
                        }
                    }
                }
            };
            
            function createOrUpdateChart(symptomKey) {
                const symptom = surveyData[symptomKey];
                const chartData = {
                    labels: ['0 Days/Week', '1 Day/Week', '2-3 Days/Week', '4-7 Days/Week'],
                    datasets: [{
                        label: 'Number of Respondents',
                        data: symptom.data,
                        backgroundColor: [
                            'rgba(59, 130, 246, 0.2)',
                            'rgba(59, 130, 246, 0.4)',
                            'rgba(59, 130, 246, 0.6)',
                            'rgba(59, 130, 246, 0.8)',
                        ],
                        borderColor: [
                            'rgba(59, 130, 246, 1)',
                            'rgba(59, 130, 246, 1)',
                            'rgba(59, 130, 246, 1)',
                            'rgba(59, 130, 246, 1)',
                        ],
                        borderWidth: 1
                    }]
                };

                if (symptomChart) {
                    symptomChart.data = chartData;
                    symptomChart.options.plugins.title = { display: true, text: symptom.title };
                    symptomChart.update();
                } else {
                    symptomChart = new Chart(ctx, {
                        type: 'bar',
                        data: chartData,
                        options: {
                            ...chartOptions,
                            plugins: {
                                ...chartOptions.plugins,
                                title: {
                                    display: true,
                                    text: symptom.title,
                                    font: { size: 18, weight: 'bold' },
                                    padding: { top: 10, bottom: 20 }
                                }
                            }
                        }
                    });
                }

                document.getElementById('explanation-title').innerText = symptom.title;
                document.getElementById('explanation-text').innerText = symptom.explanation;
            }

            const buttons = document.querySelectorAll('.symptom-btn');
            buttons.forEach(button => {
                button.addEventListener('click', () => {
                    const symptomKey = button.dataset.symptom;
                    
                    buttons.forEach(btn => btn.classList.remove('active-btn'));
                    button.classList.add('active-btn');
                    
                    createOrUpdateChart(symptomKey);
                });
            });

            document.querySelector('.symptom-btn[data-symptom="burningSensation"]').click();
        });
    </script>
</body>
</html>

