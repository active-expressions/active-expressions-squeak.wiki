```smalltalk
shortStream := (FileDirectory uri: 'fileouts') newFileNamed: 'short.md'.
shortStream nextPutAll: '```'; cr.
longStream := (FileDirectory uri: 'fileouts') newFileNamed: 'long.md'.

rewriter := (OhmSmalltalk synthesizedAttribute: AExpInstanceVariableAssignmentRewriter new).
rewriter variablesToBeReplaced: #().

counter := 0.
errorCounter := 0.

'Compiling code for every method of every class.'
	displayProgressFrom: 1
	to: Smalltalk allClasses size
	during: [:classBar |
		Smalltalk allClasses doWithIndex: [:class :classIndex |
			('Testing ' , class printString , ' for compile errors.')
				displayProgressFrom: 1
				to: class methodDict values size
				during: [:methodBar |
					class methodDict values doWithIndex: [:method :methodIndex |
						| source newSource errorType |
						errorType := #none.
						source := method getSource.
						grammar := OhmSmalltalk match: source startingFrom: #MethodDeclaration.
						[newSource := rewriter value: (grammar)]
							ifError: [errorType := #rewriter].
						errorType == #none ifTrue: [
							[Compiler format: newSource in: class notifying: nil]
								ifError: [errorType := #compiler]].
						
						errorType ~= #none ifTrue: [
							longStream
								nextPutAll: '#### `';
								nextPutAll: class printString;
								nextPutAll: ' >> ';
								nextPutAll: method selector;
								nextPut: $`; cr;
								nextPutAll: '```smalltalk'; cr;
								nextPutAll: method getSource; cr;
								nextPutAll: '```'; cr.
							
							errorType == #compiler ifTrue: [
								longStream
									nextPutAll: '##### Rewriter Output'; cr;
								 	nextPutAll: '```smalltalk```'; cr;
									nextPutAll: newSource; cr;
									nextPutAll: '```'; cr].

							longStream
								cr; nextPutAll: '---'; cr; cr.
								
							shortStream
								nextPutAll: class printString;
								nextPutAll: ' >> ';
								nextPutAll: method selector;
								nextPut: $`; cr;
								nextPutAll: '```'.
							
							errorCounter := errorCounter + 1].
						counter := counter + 1.
						methodBar value: methodIndex]].
			classBar value: classIndex]].
shortStream close.
longStream close.
```