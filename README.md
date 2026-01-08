# py
import pandas as pd

# 1. Load the data
# Assuming the file is in the same directory. 
# We use None for sheet_name to load all sheets as a dictionary.
file_path = 'test_data.xlsx'
all_sheets = pd.read_excel(file_path, sheet_name=None)

# Combine all sheets into one DataFrame
df = pd.concat(all_sheets.values())

# 2. Filter by Index Range (366000 to 368000 inclusive)
# Note: The prompt specifies "rows with index between", which usually implies labels.
df = df.loc[366000:368000]

# 3. Preprocessing (The "Clean First" steps)
# Drop rows with NaNs
df = df.dropna()

# Remove rows where Quantity < 0 or Price < 0
df = df[(df['Quantity'] >= 0) & (df['Price'] >= 0)]

# Keep only invoices whose IDs are purely numeric
# Convert to string first to check, then filter
df = df[df['Invoice'].astype(str).str.isnumeric()]

# Calculate Revenue for later use
df['Revenue'] = df['Quantity'] * df['Price']

# --- REPORTING RESULTS ---

# A. Unique Invoices and Customers
unique_invoices = df['Invoice'].nunique()
unique_customers = df['Customer ID'].nunique()

# B. Country Statistics
country_counts = df.groupby('Country')['Invoice'].nunique().sort_values(ascending=False)

# Most Orders
most_orders_country = country_counts.index[0]
most_orders_val = country_counts.iloc[0]
countries_with_most = (country_counts == most_orders_val).sum()

# Fewest Orders (Handling ties alphabetically as per hints)
min_val = country_counts.min()
fewest_options = country_counts[country_counts == min_val].sort_index()
fewest_orders_country = fewest_options.index[0]
fewest_orders_val = min_val
countries_with_fewest = len(fewest_options)

# C. Most Frequently Sold Item
# Group by Description, sum quantities and revenue
item_stats = df.groupby('Description').agg({
    'Quantity': 'sum',
    'Revenue': 'sum'
}).sort_values(by='Quantity', ascending=False)

most_sold_item = item_stats.index[0]
most_sold_qty = item_stats.iloc[0]['Quantity']
most_sold_rev = item_stats.iloc[0]['Revenue']

# --- PRINTING THE REPORT ---
print(f"Unique Invoices: {unique_invoices}")
print(f"Unique Customers: {unique_customers}")
print(f"Most Orders: {most_orders_country} ({most_orders_val} invoices, {countries_with_most} countries total)")
print(f"Fewest Orders: {fewest_orders_country} ({fewest_orders_val} invoices, {countries_with_fewest} countries total)")
print(f"Most Sold Item: {most_sold_item} (Sold {most_sold_qty} times, Revenue: {most_sold_rev:.2f})")
