New chipsec release today or tomorrow.

	Discussing new features. 

	

PR 1686: Updating third party tool in requirements.txt.
	Create automated tests for PR
		Check if existing github flow ci job.
		We should include automated tests.


	Discuss about creating a chipsec tool repository for separate tools or keep in repo
		Include tiano compress in python?
		License issue of third-party.
Maybe use git submodules.

General improvements: type hints, prints. Logging changes, return codes, remove deprecated functions, api updates.
	Two discussions:
		Addition of return codes:[ https://github.com/chipsec/chipsec/discussions/1642](https://github.com/chipsec/chipsec/discussions/1642)
Remove deprecated logging functions:[ https://github.com/chipsec/chipsec/discussions/1589](https://github.com/chipsec/chipsec/discussions/1589)

Chipsec executable support (dxe executable) apparently brings problems, and is proposed to be removed. Check with Jesse and Mickey whether they still use it. Or anyone else.
Created discussion in https://github.com/chipsec/chipsec/discussions/1705 

Intel innovation team: Chipsec experimental https://github.com/chipsec/ChipsecExperimental  created for innovation.
	There are different branches in general the changes for config parsing. (ideas discussed in https://github.com/chipsec/chipsec/wiki/CHIPSEC-2.0.0) 
	Applying new ideas and rebased from newer chipsec. Idea is to keep discussion and tests in this repository.

Chipsec doesn’t support compression scheme lzma f86  useful to extract or parse uefi images.  Used in HPE images. Is supported in UEFI Tool.  it  is defined guid  in edk2 https://edk2-docs.gitbook.io/edk-ii-build-specification/5_meta-data_file_specifications/52_tools_def_txt
Sample from UEFI Tool: https://github.com/LongSoft/UEFITool/issues/197

Better to use Microsoft Teams for the meeting next time.