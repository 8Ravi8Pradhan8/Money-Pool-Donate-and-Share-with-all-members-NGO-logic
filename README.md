# Money-Pool-Donate-and-Share-with-all-members-NGO-logic
Creating an NGO on a global level and creating an app, where people can donate what they can and the pool dividend is shared to all member, where one can withdraw money directly to their bank account after all taxes. #Taxes  where applicable. We looking for people who can realise and run this idea in today's world. let's HELP eachother globally 
# Members of the pool
members = ["Ravi", "Amina", "Amirav","Amyrah","Diwash", "Namita", "Nandish","Arun","Meena","Jaya","Jhanavi"]

# Initialize balances
pool_total = 0
dividends = {member: 0 for member in members}

def donate(donor, amount):
    global pool_total
    
    # Add donation to total
    pool_total += amount
    
    # Recalculate dividend
    share_per_member = pool_total / len(members)
    for member in members:
        dividends[member] = share_per_member
    
    # Show updated status
    print(f"\n{donor} donated ${amount}")
    print(f"Total Pool: ${pool_total}")
    print("Updated dividends:")
    for member, share in dividends.items():
        print(f"{member}: ${share:.2f}")

# Program loop
print("Donation Pool Program (type 'exit' to stop)\n")

while True:
    donor = input("Enter donor name: ").strip()
    if donor.lower() == "exit":
        print("\nExiting program. Final Pool Summary:")
        print(f"Total Pool: ${pool_total}")
        for member, share in dividends.items():
            print(f"{member}: ${share:.2f}")
        break
    
    if donor not in members:
        print("Invalid donor! Please enter a valid member name.")
        continue
    
    try:
        amount = float(input("Enter donation amount: "))
        if amount <= 0:
            print("Amount must be greater than 0.")
            continue
        donate(donor, amount)
    except ValueError:
        print("Invalid amount! Please enter a number.")
