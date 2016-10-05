Text input example

							`cardAttachment = new CardAttachment();`
							`cardAttachment.setTitle("Input Cards");`
							`cardAttachment.setDescription("Please select the type of text input you want to test");`
							
							`cardAttachment.setUuid("c8d76947-f9c9-453e-b682-"+UUID.randomUUID().toString().split("-")[4]);`
							
							`List<OptionItem> textOptions = new ArrayList<CardAttachment.OptionItem>();`
							`textOptions.add(new OptionItem("c8d76947-f9c9-453e-b682-14724e79ba0a", "Text"));`
							`textOptions.add(new OptionItem("c8d76947-f9c9-453e-b682-14724e79ba0e", CardAttachment.TextInput.TYPE_EMAIL.toUpperCase()));`
							`textOptions.add(new OptionItem("c8d76947-f9c9-453e-b682-14724e79ba0f", CardAttachment.TextInput.TYPE_NUMBER.toUpperCase()));`
							`textOptions.add(new OptionItem("c8d76947-f9c9-453e-b682-14724e79ba0g", CardAttachment.TextInput.TYPE_PASSWORD.toUpperCase()));`
							`textOptions.add(new OptionItem("c8d76947-f9c9-453e-b682-14724e79ba0h", CardAttachment.TextInput.TYPE_URL.toUpperCase()));`
							`textOptions.add(new OptionItem("c8d76947-f9c9-453e-b682-14724e79ba0i", "Format"));`
							
							`cardAttachment.addInput(new CardAttachment.ChecklistInput("Select one", textOptions).setDefaultValue(textOptions.get(1)));`
							
							`avaamo.sendCardAttachment(cardAttachment, cuuid);`
							`break;`
