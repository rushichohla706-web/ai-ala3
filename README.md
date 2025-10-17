<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TravelEasy - Your Personal Travel Assistant</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .chat-container {
            width: 100%;
            max-width: 800px;
            height: 90vh;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }

        .chat-header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 25px;
            text-align: center;
        }

        .chat-header h1 {
            font-size: 24px;
            margin-bottom: 5px;
        }

        .chat-header p {
            font-size: 14px;
            opacity: 0.9;
        }

        .chat-messages {
            flex: 1;
            overflow-y: auto;
            padding: 20px;
            background: #f5f5f5;
        }

        .message {
            margin-bottom: 15px;
            animation: fadeIn 0.3s ease-in;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .message.bot {
            text-align: left;
        }

        .message.user {
            text-align: right;
        }

        .message-content {
            display: inline-block;
            padding: 12px 18px;
            border-radius: 18px;
            max-width: 80%;
            word-wrap: break-word;
            white-space: pre-wrap;
        }

        .message.bot .message-content {
            background: white;
            color: #333;
            border: 1px solid #e0e0e0;
            text-align: left;
        }

        .message.user .message-content {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }

        .chat-input-container {
            padding: 20px;
            background: white;
            border-top: 1px solid #e0e0e0;
            display: flex;
            gap: 10px;
        }

        #userInput {
            flex: 1;
            padding: 12px 18px;
            border: 2px solid #e0e0e0;
            border-radius: 25px;
            font-size: 15px;
            outline: none;
            transition: border-color 0.3s;
        }

        #userInput:focus {
            border-color: #667eea;
        }

        #sendBtn {
            padding: 12px 30px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 15px;
            font-weight: bold;
            transition: transform 0.2s;
        }

        #sendBtn:hover {
            transform: scale(1.05);
        }

        #sendBtn:active {
            transform: scale(0.95);
        }

        .welcome-message {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 15px;
            margin-bottom: 15px;
        }

        .welcome-message h2 {
            margin-bottom: 10px;
            font-size: 20px;
        }

        .welcome-message ul {
            margin-left: 20px;
            line-height: 1.8;
        }

        ::-webkit-scrollbar {
            width: 8px;
        }

        ::-webkit-scrollbar-track {
            background: #f1f1f1;
        }

        ::-webkit-scrollbar-thumb {
            background: #667eea;
            border-radius: 4px;
        }

        ::-webkit-scrollbar-thumb:hover {
            background: #764ba2;
        }
    </style>
</head>
<body>
    <div class="chat-container">
        <div class="chat-header">
            <h1>🌍 TravelEasy - Your Personal Travel Assistant ✈️</h1>
            <p>Plan your perfect trip with our intelligent chatbot</p>
        </div>
        
        <div class="chat-messages" id="chatMessages">
            <div class="welcome-message">
                <h2>Welcome to TravelEasy! 👋</h2>
                <p>I can help you with:</p>
                <ul>
                    <li>✈️ Flight information and booking tips</li>
                    <li>🏨 Hotel recommendations</li>
                    <li>🌍 Popular destinations worldwide</li>
                    <li>📋 Travel requirements (visa, passport)</li>
                    <li>💰 Budget planning</li>
                    <li>🌤️ Weather and best times to visit</li>
                    <li>🎒 Packing tips</li>
                    <li>🛡️ Travel safety advice</li>
                </ul>
                <p style="margin-top: 15px;"><strong>Try asking:</strong> "Show me popular destinations" or "Tell me about Paris" or "Budget travel tips"</p>
                <p style="margin-top: 10px; font-size: 13px; opacity: 0.9;">Type 'bye' or 'exit' to end the conversation</p>
            </div>
        </div>
        
        <div class="chat-input-container">
            <input type="text" id="userInput" placeholder="Type your message here..." autocomplete="off">
            <button id="sendBtn">Send</button>
        </div>
    </div>

    <script>
        const chatMessages = document.getElementById('chatMessages');
        const userInput = document.getElementById('userInput');
        const sendBtn = document.getElementById('sendBtn');

        // Store user data
        const userData = {
            destination: null,
            budget: null,
            travelers: null,
            tripType: null
        };

        function addMessage(content, isUser = false) {
            const messageDiv = document.createElement('div');
            messageDiv.className = `message ${isUser ? 'user' : 'bot'}`;
            
            const contentDiv = document.createElement('div');
            contentDiv.className = 'message-content';
            contentDiv.textContent = content;
            
            messageDiv.appendChild(contentDiv);
            chatMessages.appendChild(messageDiv);
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }

        function getBotResponse(input) {
            const lowerInput = input.toLowerCase().trim();

            // Exit conditions
            if (['bye', 'exit', 'quit', 'goodbye', 'see you'].includes(lowerInput)) {
                return "Safe travels! Thank you for using TravelEasy. Have a wonderful trip! 🌟";
            }

            // Empty input
            if (lowerInput === '') {
                return "I didn't catch that. Please type your question or request.";
            }

            // Greetings
            if (['hi', 'hello', 'hey', 'good morning', 'good afternoon', 'good evening', 'greetings'].includes(lowerInput)) {
                return "Hello! Welcome to TravelEasy! Ready to plan an amazing adventure? What can I help you with today?";
            }

            // How are you
            if (lowerInput.includes('how are you') || lowerInput.includes('how do you do')) {
                return "I'm doing great, thank you for asking! I'm excited to help you plan your trip. How about you?";
            }

            // Help command
            if (lowerInput === 'help' || lowerInput.includes('what can you do')) {
                return `I can help you with:
✓ Finding flights and comparing prices
✓ Hotel recommendations and bookings
✓ Destination suggestions based on your interests
✓ Travel requirements (visa, passport, vaccinations)
✓ Budget planning and cost estimates
✓ Weather information for destinations
✓ Travel insurance information
✓ Packing tips and travel advice

Just ask me anything related to travel planning!`;
            }

            // Popular destinations
            if (lowerInput.includes('destination') || lowerInput.includes('where should i go') || 
                lowerInput.includes('where to travel') || lowerInput.includes('places to visit')) {
                return `Great question! Here are some popular destinations by category:

🏖️ BEACH DESTINATIONS:
• Maldives - Crystal clear waters and luxury resorts
• Bali, Indonesia - Tropical paradise with culture
• Cancun, Mexico - Beautiful beaches and nightlife

🏔️ MOUNTAIN/ADVENTURE:
• Swiss Alps, Switzerland - Stunning mountain scenery
• Nepal - Himalayan trekking and culture
• New Zealand - Adventure sports paradise

🏛️ CULTURAL/HISTORICAL:
• Rome, Italy - Ancient history and art
• Kyoto, Japan - Traditional temples and culture
• Cairo, Egypt - Pyramids and ancient wonders

🌆 CITY BREAKS:
• Paris, France - Romance and culture
• New York, USA - The city that never sleeps
• Dubai, UAE - Modern luxury and shopping

Which type interests you?`;
            }

            // Paris
            if (lowerInput.includes('paris')) {
                return `Paris, the City of Light! 🗼
• Best time to visit: April-June or September-October
• Must-see: Eiffel Tower, Louvre, Notre-Dame, Champs-Élysées
• Average daily budget: $150-250 per person
• Language: French (English widely spoken in tourist areas)
• Currency: Euro (EUR)

Would you like hotel recommendations or flight information?`;
            }

            // Maldives
            if (lowerInput.includes('maldives')) {
                return `The Maldives - Paradise on Earth! 🏝️
• Best time to visit: November-April (dry season)
• Perfect for: Honeymoons, diving, luxury relaxation
• Average cost: $300-500+ per day (all-inclusive resorts)
• Requirements: Visa on arrival for most nationalities
• Activities: Snorkeling, diving, water sports, spa treatments

Would you like resort recommendations?`;
            }

            // Dubai
            if (lowerInput.includes('dubai')) {
                return `Dubai - Modern Marvel! 🏙️
• Best time to visit: November-March (cooler weather)
• Must-see: Burj Khalifa, Dubai Mall, Palm Jumeirah, Desert Safari
• Average budget: $200-400 per day
• Currency: UAE Dirham (AED)
• Note: Dress modestly in public areas, respect local customs

Interested in desert safari or city tour packages?`;
            }

            // Bali
            if (lowerInput.includes('bali')) {
                return `Bali - Island of Gods! 🌺
• Best time: April-October (dry season)
• Popular areas: Ubud (culture), Seminyak (beach), Canggu (surfing)
• Budget-friendly: $30-50 per day possible
• Activities: Temple visits, rice terraces, yoga, surfing
• Visa: Free 30-day visa on arrival for many countries

Need hotel or activity recommendations?`;
            }

            // Japan
            if (lowerInput.includes('japan') || lowerInput.includes('tokyo') || lowerInput.includes('kyoto')) {
                return `Japan - Land of the Rising Sun! 🗾
• Best time: Spring (cherry blossoms) or Fall (autumn colors)
• Must-visit: Tokyo, Kyoto, Osaka, Mount Fuji
• Average budget: $100-200 per day
• Language: Japanese (limited English, translation apps helpful)
• JR Pass: Highly recommended for train travel
• Culture: Very safe, clean, and respectful society

Would you like itinerary suggestions?`;
            }

            // Flight information
            if (lowerInput.includes('flight') || lowerInput.includes('plane') || 
                lowerInput.includes('airplane') || lowerInput.includes('fly')) {
                return `Looking for flight information! ✈️
• Economy class: Budget-friendly option
• Premium Economy: Extra legroom and comfort
• Business class: Luxury with lie-flat seats
• First class: Ultimate luxury experience

💡 BOOKING TIPS:
• Book 2-3 months in advance for best prices
• Tuesday and Wednesday flights are often cheaper
• Use incognito mode when searching to avoid price increases
• Compare prices on multiple booking sites

Where are you planning to fly to?`;
            }

            // Hotel information
            if (lowerInput.includes('hotel') || lowerInput.includes('accommodation') || 
                lowerInput.includes('stay') || lowerInput.includes('resort')) {
                return `Let's find you the perfect place to stay! 🏨

🏨 ACCOMMODATION TYPES:
• Budget Hotels: $30-80 per night
• Mid-range Hotels: $80-200 per night
• Luxury Hotels: $200-500+ per night
• Hostels: $10-30 per night (great for solo travelers)
• Airbnb/Vacation Rentals: Varies, good for families
• All-inclusive Resorts: $150-400+ per night

💡 BOOKING TIPS:
• Read recent reviews carefully
• Check location on map before booking
• Look for free cancellation options
• Book directly with hotel for best rates sometimes

What's your budget range for accommodation?`;
            }

            // Budget/cost questions
            if (lowerInput.includes('budget') || lowerInput.includes('cost') || 
                lowerInput.includes('price') || lowerInput.includes('expensive') || 
                lowerInput.includes('cheap') || lowerInput.includes('affordable')) {
                return `Let's talk about travel budgets! 💰

📊 AVERAGE DAILY COSTS (per person):
• Budget Travel: $30-50/day
  - Hostels, street food, public transport, free activities
• Mid-range Travel: $100-150/day
  - 3-star hotels, restaurants, some tours, taxis
• Luxury Travel: $300+/day
  - 5-star hotels, fine dining, private tours, premium experiences

💡 MONEY-SAVING TIPS:
• Travel in shoulder season (not peak tourist season)
• Use public transportation
• Eat at local restaurants, not touristy spots
• Book accommodation with kitchen facilities
• Look for free walking tours and activities

What's your approximate budget for the entire trip?`;
            }

            // Visa and passport
            if (lowerInput.includes('visa') || lowerInput.includes('passport') || 
                lowerInput.includes('requirement') || lowerInput.includes('document')) {
                return `Important travel document information! 📋

✓ PASSPORT:
• Must be valid for at least 6 months beyond travel dates
• Check if you need any blank pages (usually 2-3 required)
• Make copies and store separately from original

✓ VISA REQUIREMENTS:
• Vary by destination and your nationality
• Some countries offer visa-on-arrival
• Others require advance application (can take weeks)
• Check official embassy websites for accurate info

✓ OTHER DOCUMENTS:
• Travel insurance proof
• Hotel bookings
• Return flight tickets
• Vaccination certificates (if required)

⚠️ Always check current requirements 2-3 months before travel!

Which country are you planning to visit?`;
            }

            // Travel insurance
            if (lowerInput.includes('insurance')) {
                return `Travel insurance is highly recommended! 🛡️

📋 COVERAGE TYPICALLY INCLUDES:
• Medical emergencies and hospital stays
• Trip cancellation/interruption
• Lost or delayed baggage
• Flight delays and cancellations
• Emergency evacuation

💰 COST: Usually 4-8% of total trip cost

💡 TIPS:
• Buy as soon as you book your trip
• Read policy details carefully
• Check if credit card offers travel insurance
• Keep emergency numbers handy

Would you like recommendations for insurance providers?`;
            }

            // Weather
            if (lowerInput.includes('weather') || lowerInput.includes('climate') || 
                lowerInput.includes('temperature') || lowerInput.includes('when to visit')) {
                return `Weather is crucial for trip planning! 🌤️

🌍 GENERAL GUIDELINES:
• Europe: Best in May-September (warm, fewer crowds in shoulder season)
• Southeast Asia: November-February (cooler and dry)
• Caribbean: December-April (dry season)
• Australia/NZ: December-February (summer)
• Middle East: October-April (avoid extreme summer heat)

💡 CONSIDERATIONS:
• Peak season = Better weather but higher prices and crowds
• Shoulder season = Good balance of weather and prices
• Off-season = Cheapest but may have rain/cold weather

Which destination's weather do you want to know about?`;
            }

            // Packing
            if (lowerInput.includes('pack') || lowerInput.includes('luggage') || 
                lowerInput.includes('baggage') || lowerInput.includes('what to bring')) {
                return `Let me help you pack smart! 🎒

✅ ESSENTIALS FOR EVERY TRIP:
• Passport & copies of important documents
• Medications & prescriptions
• Phone charger & universal adapter
• Comfortable walking shoes
• Weather-appropriate clothing
• Toiletries (in carry-on compliant sizes)
• Money/cards in multiple locations

💡 PACKING TIPS:
• Roll clothes instead of folding (saves space)
• Use packing cubes for organization
• Wear bulkiest items during travel
• Pack outfits, not individual items
• Leave room for souvenirs
• Keep valuables in carry-on luggage

📦 LUGGAGE LIMITS:
• Check your airline's weight/size restrictions
• Carry-on typically: 7-10kg, dimensions around 55x40x20cm

Is this for a specific type of trip (beach, business, adventure)?`;
            }

            // Solo travel
            if (lowerInput.includes('solo') || lowerInput.includes('alone') || lowerInput.includes('single')) {
                return `Solo travel can be incredibly rewarding! 🚶

✨ BENEFITS:
• Complete freedom with your schedule
• Easier to meet other travelers
• Personal growth and confidence
• Go at your own pace

🛡️ SAFETY TIPS:
• Share itinerary with family/friends
• Stay in well-reviewed accommodations
• Keep emergency numbers saved
• Trust your instincts
• Join group tours/activities to meet people

🌍 BEST DESTINATIONS FOR SOLO TRAVELERS:
• Japan - Very safe and easy to navigate
• New Zealand - Adventure and friendly locals
• Portugal - Affordable and welcoming
• Thailand - Backpacker-friendly with great hostels

Are you planning your first solo trip?`;
            }

            // Family travel
            if (lowerInput.includes('family') || lowerInput.includes('kids') || lowerInput.includes('children')) {
                return `Family travel requires extra planning! 👨‍👩‍👧‍👦

🎯 FAMILY-FRIENDLY DESTINATIONS:
• Orlando, USA - Theme parks galore
• Costa Rica - Nature and adventure for all ages
• Singapore - Safe, clean, lots of attractions
• Denmark - Legoland and fairy tale castles

💡 TIPS FOR TRAVELING WITH KIDS:
• Book direct flights when possible
• Choose accommodation with kitchen facilities
• Pack snacks and entertainment for travel days
• Don't over-schedule - kids need downtime
• Look for hotels with kids' clubs
• Consider all-inclusive resorts

📋 PACKING FOR KIDS:
• Extra clothes (kids get messy!)
• Medications and first aid kit
• Favorite toys/comfort items
• Sunscreen and hats

How old are your children?`;
            }

            // Honeymoon
            if (lowerInput.includes('honeymoon') || lowerInput.includes('romantic')) {
                return `Congratulations! Let's plan a romantic getaway! 💑

❤️ TOP HONEYMOON DESTINATIONS:
• Maldives - Overwater bungalows and privacy
• Santorini, Greece - Stunning sunsets and whitewashed villages
• Bora Bora - Tropical paradise
• Paris, France - City of love
• Bali, Indonesia - Culture and beaches
• Seychelles - Pristine beaches and luxury

✨ HONEYMOON TIPS:
• Book well in advance for best deals
• Mention it's your honeymoon - many places offer perks!
• Consider all-inclusive resorts for relaxation
• Mix relaxation with some adventure
• Splurge on special experiences

What's your honeymoon budget range?`;
            }

            // Adventure travel
            if (lowerInput.includes('adventure') || lowerInput.includes('hiking') || 
                lowerInput.includes('trekking') || lowerInput.includes('extreme')) {
                return `Ready for an adventure! 🏔️

⛰️ TOP ADVENTURE DESTINATIONS:
• New Zealand - Bungee jumping, skydiving, hiking
• Nepal - Himalayan treks, Everest base camp
• Costa Rica - Zip-lining, rafting, wildlife
• Iceland - Glaciers, volcanoes, northern lights
• Patagonia - Epic hiking and landscapes

🎯 POPULAR ACTIVITIES:
• White water rafting
• Rock climbing
• Scuba diving
• Paragliding
• Safari tours

⚠️ SAFETY FIRST:
• Book with reputable operators
• Get travel insurance covering adventure activities
• Be honest about fitness level
• Follow guide instructions

What type of adventure interests you?`;
            }

            // Food
            if (lowerInput.includes('food') || lowerInput.includes('cuisine') || 
                lowerInput.includes('eat') || lowerInput.includes('restaurant')) {
                return `Food is a huge part of travel! 🍽️

🍕 TOP FOODIE DESTINATIONS:
• Italy - Pasta, pizza, gelato
• Japan - Sushi, ramen, street food
• Thailand - Pad thai, curries, street food
• France - Pastries, cheese, wine
• Mexico - Tacos, mole, fresh seafood

💡 FOOD TRAVEL TIPS:
• Try local street food (check if it's busy = fresh)
• Ask locals for restaurant recommendations
• Take a food tour in new cities
• Learn basic phrases like 'no spicy' or food allergies
• Be adventurous but careful with food safety

Any dietary restrictions I should know about?`;
            }

            // Currency/money
            if (lowerInput.includes('currency') || lowerInput.includes('money') || 
                lowerInput.includes('exchange') || lowerInput.includes('atm') || lowerInput.includes('credit card')) {
                return `Managing money while traveling! 💳

💰 BEST PRACTICES:
• Notify your bank before traveling
• Carry multiple payment methods (cards + cash)
• Use ATMs for best exchange rates
• Avoid airport currency exchange (high fees)
• Keep some local currency for small purchases

💳 CREDIT CARDS:
• Look for cards with no foreign transaction fees
• Visa/Mastercard accepted almost everywhere
• American Express less widely accepted

🏧 ATM TIPS:
• Use bank ATMs, avoid standalone machines
• Decline conversion offer - let your bank convert
• Withdraw larger amounts less frequently (reduce fees)

⚠️ SAFETY:
• Don't carry all money in one place
• Use hotel safe for extra cash/cards

Which country's currency do you need information about?`;
            }

            // Safety
            if (lowerInput.includes('safe') || lowerInput.includes('safety') || 
                lowerInput.includes('dangerous') || lowerInput.includes('crime')) {
                return `Safety is always a priority! 🛡️

✅ GENERAL SAFETY TIPS:
• Research your destination beforehand
• Register with your embassy if traveling internationally
• Keep copies of important documents
• Share itinerary with family/friends
• Trust your instincts

🚨 AVOID:
• Displaying expensive jewelry/electronics
• Walking alone late at night in unfamiliar areas
• Leaving drinks unattended
• Sharing too much on social media in real-time

📱 EMERGENCY PREP:
• Save emergency numbers in phone
• Download offline maps
• Know location of nearest embassy
• Keep phone charged

🌍 SAFEST DESTINATIONS:
• Iceland, Japan, Singapore, Switzerland, New Zealand

Which destination's safety are you concerned about?`;
            }

            // Thank you
            if (lowerInput.includes('thank')) {
                return "You're very welcome! Happy to help with your travel planning! 😊\nIs there anything else you'd like to know?";
            }

            // Yes responses
            if (['yes', 'yeah', 'yep', 'sure', 'ok', 'okay'].includes(lowerInput)) {
                return "Great! What would you like to know more about?";
            }

            // No responses
            if (['no', 'nope', 'nah'].includes(lowerInput)) {
                return "No problem! Let me know if you need anything else.";
            }

            // Default response
            return "I'm not quite sure about that. Could you try rephrasing?\nYou can ask me about destinations, flights, hotels, budget, travel tips, or type 'help' for more options.";
        }

        function sendMessage() {
            const message = userInput.value.trim();
            if (message === '') return;

            // Add user message
            addMessage(message, true);
            userInput.value = '';

            // Get bot response
            setTimeout(() => {
                const response = getBotResponse(message);
                addMessage(response, false);
            }, 500);
        }

        sendBtn.addEventListener('click', sendMessage);
        userInput.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') {
                sendMessage();
            }
        });

        // Focus input on load
        userInput.focus();
    </script>
</body>
</html>
