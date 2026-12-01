AutoWorth AI – Car Price Predictor



Live application: https://car-price-predictionn.vercel.app/
Project overview
AutoWorth AI is a browser-based used-car price prediction demonstration. A user selects a car's brand, fuel type and transmission, then enters its age, kilometres driven and number of previous owners. The application estimates an illustrative resale price in Indian lakhs.

The live application describes its training data as 800 synthetic listings generated from a depreciation formula. Therefore, its predictions are demonstrations of a machine-learning workflow and are not verified market valuations.
Input features
Feature	Description
Brand	Manufacturer/brand of the car
Fuel	Petrol, Diesel, CNG or Electric
Transmission	Manual or Automatic
Age (years)	Approximate age of the car
Kilometres driven	Total distance travelled
Previous owners	Number of previous owners
Price (lakhs)	Synthetic target resale price in INR lakhs


Dataset included
car_price_prediction_dataset.csv contains 800 generated example records with the six input features and the target price_lakhs.

Dataset limitation: This is a synthetic educational dataset created to match the inputs and illustrative depreciation concept described by the live website. It is not scraped from dealerships, classifieds, or verified vehicle sales. The generated values are not real market prices. The website itself states that its 800 listings are synthetic.
How the project works
1. Collect car details from the user.
2. Convert categorical fields (brand, fuel and transmission) and numerical fields (age, kilometres and owners) into model-ready inputs.
3. Train a regression model using the synthetic listings.
4. Learn how the target price changes with the input features.
5. Use the trained regression model to estimate a price for the entered car details.
6. Display the estimated price in Indian lakhs.
The live page indicates that training occurs in the browser and displays training loss and R² information. Check the source code for the precise model architecture, preprocessing and train/test split before stating those implementation details in a report.
Main objective
To demonstrate how regression and depreciation-related features can be used to estimate a used car's resale value through an interactive web application.
Technologies
- HTML, CSS and JavaScript (browser-based interface)
- Machine learning regression (as implemented in the application)
- Vercel (deployment/hosting)
Confirm the exact libraries and model implementation from the project source before listing additional tools.

Future improvements
- Train and validate on real used-car sale listings with appropriate permissions.
- Include model evaluation metrics such as MAE, RMSE and R² on a held-out test set.
- Add vehicle model, year, city, mileage, engine capacity and condition.
- Compare predicted prices with current listings from reliable sources.
- Monitor data drift and retrain the model as market conditions change.
Disclaimer
This project is for educational demonstration only. The dataset is synthetic and the predicted prices are illustrative estimates, not financial or commercial valuations. Always compare real listings and obtain a professional inspection before buying or selling a vehicle.
