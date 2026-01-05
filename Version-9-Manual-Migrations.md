Migration Script for 20260105155536_AddLinkCommentPoll

```SQL
ALTER TABLE [Link] ADD [Approved] bit NULL DEFAULT CAST(0 AS bit);
ALTER TABLE [Comment] ADD [Visible] bit NULL DEFAULT CAST(0 AS bit);
ALTER TABLE [Comment] ADD [Approved] bit NULL DEFAULT CAST(0 AS bit);
ALTER TABLE [Poll] ADD [Visible] bit NULL DEFAULT CAST(0 AS bit);
ALTER TABLE [Poll] ADD [Approved] bit NULL DEFAULT CAST(0 AS bit);

IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'Id', N'ConfigKey', N'ConfigValue', N'IsEncrypted') AND [object_id] = OBJECT_ID(N'[Config]'))
          SET IDENTITY_INSERT [Config] ON;
      INSERT INTO [Config] ([Id], [ConfigKey], [ConfigValue], [IsEncrypted])
      VALUES (N'a781ef0f-c176-4794-98d4-9621251af1d3', N'Comment:RequireApproval', N'false', CAST(0 AS bit));
      IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'Id', N'ConfigKey', N'ConfigValue', N'IsEncrypted') AND [object_id] = OBJECT_ID(N'[Config]'))
          SET IDENTITY_INSERT [Config] OFF;

IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'Id', N'ConfigKey', N'ConfigValue', N'IsEncrypted') AND [object_id] = OBJECT_ID(N'[Config]'))
          SET IDENTITY_INSERT [Config] ON;
      INSERT INTO [Config] ([Id], [ConfigKey], [ConfigValue], [IsEncrypted])
      VALUES (N'f3c36a84-f340-45d9-a013-0da9a1af5cd5', N'Comment:RequireApprovalMinValue', N'5', CAST(0 AS bit));
      IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'Id', N'ConfigKey', N'ConfigValue', N'IsEncrypted') AND [object_id] = OBJECT_ID(N'[Config]'))
          SET IDENTITY_INSERT [Config] OFF;

INSERT INTO [__EFMigrationsHistory] ([MigrationId], [ProductVersion])
      VALUES (N'20260105155536_AddLinkCommentPoll', N'9.0.7');
```
