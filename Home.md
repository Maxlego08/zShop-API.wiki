Welcome to the zShop-API wiki!

# Get ShopManager and InventoryManager

```java

	@Override
	public void onEnable() {

		ShopManager manager = getProvider(ShopManager.class);
		InventoryManager inventoryManager = getProvider(InventoryManager.class);
	}

	protected <T> T getProvider(Class<T> classz) {
		RegisteredServiceProvider<T> provider = getServer().getServicesManager().getRegistration(classz);
		if (provider == null)
			return null;
		return provider.getProvider() != null ? (T) provider.getProvider() : null;
	}
```

## Commands

You have the command ``/zpl reload`` to reload the plugin.


## Errors messages:

| Message: Unable to navigate to the (your inventory name) inventory, please contact an administrator to correct the problem.<br>
| How to solve: A button of type inventory trying to access an inventory that does not have the type DEFAULT. 

## Do you still have questions ?
You can come on discord: https://discord.gg/BuRreMD