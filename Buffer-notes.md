	• Bite ordering:
		○ bite address (1-4)
		○ word address: 4, 8, 12
		○ This is Big endian bite ordering
	• Little endian:
		○ Word address is the same,
		○ bite is reversed.
	• hexdicimal system
	• The same dataset can represent 2 different numbers.
	• Can present problems if computers are running big endian vs little
		○ need to convert between the 2

	• Buffer
		○ "Mechanism for reading or manipulating streams of binary data. The Buffer class was introduced as part of the Node.js api to make it possible to interact with octet streams in the context of things like TCP streams and file system operations."
		○ Binary form -> bit
		○ to store characters, first convert to a number, then to binary.
			§ Charcode
			§ UTF-8 ->8 ones and zeros to represent any character
			
