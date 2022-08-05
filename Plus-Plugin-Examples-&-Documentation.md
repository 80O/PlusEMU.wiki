Welcome to the PlusEMU wiki!

Generally; API interfaces that have a `[Singleton]` or `[Scoped]` attribute are automatically scanned in your plugins and don't require manual registration to the service collection. Interfaces without these attributes are implemented and provided by the emulator and can be injected in your own services. However you can override these interfaces as you see fit.

As it should be easy to share source code of plugins, we recommend you reference the emulator dll through the `PLUS_EMULATOR_HOME` environment variable in your `.csproj` file. This environment variable is automatically set and updated once you build the emulator from sources.

```
<ItemGroup>
	<Reference Include="Plus Emulator">
		<HintPath>$(PLUS_EMULATOR_HOME)\Plus Emulator.dll</HintPath>
		<Private>false</Private>
		<ExcludeAssets>all</ExcludeAssets>
	</Reference>
</ItemGroup>
```

## Scenarios in plugins:

### Loading `Habbo` data upon login
Using the `IUserDataLoadingTask`, you can decorate the `Habbo` instance before its signed in.

### Reacting to `Habbo` Login & Disconnect
Using the `IAuthenticationTask` you can create new services that react to login and disconnect actions.
If you plan on loading data for the `Habbo`, use the `IUserDataLoadingTask` instead.

### Adding commands.
You can create a new command by implementing the `IChatCommand` interface. If your command is in the format of :command <username> [optional parameters] you can use the `ITargetChatCommand`.