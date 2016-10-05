### Text input example
```java
	cardAttachment = new CardAttachment();
	cardAttachment.setTitle("Input Cards");
	cardAttachment.setDescription("Please select the type of text input you want to test");
	
	List<OptionItem> textOptions = new ArrayList<CardAttachment.OptionItem>();
	textOptions.add(new OptionItem("c8d76947-f9c9-453e-b682-14724e79ba0a", "Text"));
	textOptions.add(new OptionItem("c8d76947-f9c9-453e-b682-14724e79ba0e", CardAttachment.TextInput.TYPE_EMAIL.toUpperCase()));
	textOptions.add(new OptionItem("c8d76947-f9c9-453e-b682-14724e79ba0f", CardAttachment.TextInput.TYPE_NUMBER.toUpperCase()));
	textOptions.add(new OptionItem("c8d76947-f9c9-453e-b682-14724e79ba0g", CardAttachment.TextInput.TYPE_PASSWORD.toUpperCase()));
	textOptions.add(new OptionItem("c8d76947-f9c9-453e-b682-14724e79ba0h", CardAttachment.TextInput.TYPE_URL.toUpperCase()));
	textOptions.add(new OptionItem("c8d76947-f9c9-453e-b682-14724e79ba0i", "Format"));
	
	cardAttachment.addInput(new CardAttachment.ChecklistInput("Select one", textOptions).setDefaultValue(textOptions.get(1)));
	
	avaamo.sendCardAttachment(cardAttachment, cuuid);
```


### Checklist example

```java
	List<OptionItem> options = new ArrayList<CardAttachment.OptionItem>();
	String [] uuidArray = new String[]{"c8d76947-f1c9-453e-b682-14724e79ba0a",
			"c8d76947-f2c9-453e-b682-14724e79ba0a",
			"c8d76947-f3c9-453e-b682-14724e79ba0a",
			"c8d76947-f4c9-453e-b682-14724e79ba0a",
			"c8d76947-f5c9-453e-b682-14724e79ba0a"
	
	};
	for(int index = 0 ; index < 5 ; index++){
		options.add(new OptionItem(uuidArray[index], String.valueOf(index+1)));
	}

	cardAttachment = new CardAttachment();
	cardAttachment.setTitle("Card Title");
	cardAttachment.setDescription("Card Description. This has minimal rich text capabilities as well. For example <b>Bold</b> <i>Italics</i>");
	cardAttachment.setURL("http://www.avaamo.com");
	
	cardAttachment.addInput(new CardAttachment.ChecklistInput("Select multiple", options).setDefaultValue(options.get(2)).setDefaultValue(options.get(3)));
	cardAttachment.setShowcaseImage(new File("test_image.jpg"));
	avaamo.sendCardAttachment(cardAttachment, cuuid);
```

### Poll Example

```java

	cardAttachment = new CardAttachment();
	cardAttachment.setTitle("Card Title");
	cardAttachment.setDescription("Card Description. This has minimal rich text capabilities as well. For example <b>Bold</b> <i>Italics</i>");
	cardAttachment.setURL("http://www.avaamo.com");
	cardAttachment.addInput(new CardAttachment.PollInput("Select one", options).setDefaultValue(options.get(3)));
	cardAttachment.setShowcaseImage(new File("test_image.jpg"));
	avaamo.sendCardAttachment(cardAttachment, cuuid);
```

### Picklist example

```java
	cardAttachment = new CardAttachment();
	cardAttachment.setTitle("Card Title");
	cardAttachment.setDescription("Card Description. This has minimal rich text capabilities as well. For example <b>Bold</b> <i>Italics</i>");
	cardAttachment.setURL("http://www.avaamo.com");
	cardAttachment.addInput(new CardAttachment.PicklistInput("Select one", options).setDefaultValue(options.get(2)));
	cardAttachment.setShowcaseImage(new File("test_image.jpg"));
	avaamo.sendCardAttachment(cardAttachment, cuuid);

```

### Date Example

```java
	cardAttachment = new CardAttachment();
	cardAttachment.setTitle("Card Title");
	cardAttachment.setDescription("Card Description. This has minimal rich text capabilities as well. For example <b>Bold</b> <i>Italics</i>");
	cardAttachment.setURL("http://www.avaamo.com");
	
	DateInput date1 = new CardAttachment.DateInput("Date of Birth");
	date1.setDefaultValue("1990-01-20");
	
	Input date2 = new CardAttachment.DateInput("Date of Marriage").validateAfter(date1).setDefaultValue("1989-01-20");
	
	cardAttachment.addInput(date1);
	cardAttachment.addInput(date2);
	
	avaamo.sendCardAttachment(cardAttachment, cuuid);
```

### Image attachment example

```java
	cardAttachment = new CardAttachment();
	cardAttachment.setTitle("Card Title");
	cardAttachment.setDescription("Card Description. This has minimal rich text capabilities as well. For example <b>Bold</b> <i>Italics</i>");
	cardAttachment.setURL("http://www.avaamo.com");
	cardAttachment.addInput(new CardAttachment.FileInput("Send me an image", true));
	cardAttachment.setShowcaseImage(new File("test_image.jpg"));
	avaamo.sendCardAttachment(cardAttachment, cuuid);
```

### Signature attachment example

```java 
	cardAttachment = new CardAttachment();
	cardAttachment.setTitle("Card Title");
	cardAttachment.setDescription("Card Description. This has minimal rich text capabilities as well. For example <b>Bold</b> <i>Italics</i>");
	cardAttachment.setURL("http://www.avaamo.com");
	cardAttachment.addInput(new CardAttachment.SignatureInput("Please sign here"));
	avaamo.sendCardAttachment(cardAttachment, cuuid);
```

### File attachment example

```java
	cardAttachment = new CardAttachment();
	cardAttachment.setTitle("Card Title");
	cardAttachment.setDescription("Card Description. This has minimal rich text capabilities as well. For example <b>Bold</b> <i>Italics</i>");
	cardAttachment.setURL("http://www.avaamo.com");
	cardAttachment.addInput(new CardAttachment.FileInput("Send me a file"));
	cardAttachment.setShowcaseImage(new File("test_image.jpg"));
	avaamo.sendCardAttachment(cardAttachment, cuuid);
```

### Location attachment example

```java
	cardAttachment = new CardAttachment();
	cardAttachment.setTitle("Card Title");
	cardAttachment.setDescription("Card Description. This has minimal rich text capabilities as well. For example <b>Bold</b> <i>Italics</i>");
	cardAttachment.setURL("http://www.avaamo.com");
	cardAttachment.addInput(new CardAttachment.LocationInput("Attach your current location"));
	avaamo.sendCardAttachment(cardAttachment, cuuid);
```

### Section example

```java
	cardAttachment = new CardAttachment();
	cardAttachment.setTitle("Card Title");
	cardAttachment.setDescription("Card Description. This has minimal rich text capabilities as well. For example <b>Bold</b> <i>Italics</i>");
	cardAttachment.setURL("http://www.avaamo.com");
	cardAttachment.addInput(new CardAttachment.SectionInput("Contact Person", "+ add new contact person")
			.addInput(new CardAttachment.TextInput("Phone number", "", true).setSubType(TextInput.TYPE_NUMBER))
			.addInput(new CardAttachment.TextInput("Email", "abc@xyz.com").setSubType(TextInput.TYPE_EMAIL))
			.addInput(new CardAttachment.FileInput("Picture", true))
			);
	avaamo.sendCardAttachment(cardAttachment, cuuid);

```

### Rating input example

```java
	cardAttachment = new CardAttachment();
	cardAttachment.setTitle("Card Title");
	cardAttachment.setDescription("Card Description. This has minimal rich text capabilities as well. For example <b>Bold</b> <i>Italics</i>");
	cardAttachment.setURL("http://www.avaamo.com");
	cardAttachment.addInput(new CardAttachment.RatingInput("How do you rate this bot?").setDefaultValue("4"));
	cardAttachment.setShowcaseImage(new File("test_image.jpg"));
	avaamo.sendCardAttachment(cardAttachment, cuuid);

```

### Approve example

```java
	cardAttachment = new CardAttachment();
	cardAttachment.setTitle("Card Title");
	cardAttachment.setDescription("Card Description. This has minimal rich text capabilities as well. For example <b>Bold</b> <i>Italics</i>");
	cardAttachment.setURL("http://www.avaamo.com");
	cardAttachment.addInput(new CardAttachment.ApprovalInput("Do you agree?").setDefaultValue("yes"));
	cardAttachment.setShowcaseImage(new File("test_image.jpg"));
	avaamo.sendCardAttachment(cardAttachment, cuuid);

```