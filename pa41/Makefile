include ../scripts/student-assignment.mk

test: test-native
.PHONY: test-native
ifeq ($(origin RUSTGM_TEST_APP),file)
test-native: all
endif
test-native:
	$(PYTHON) "$(ROOT)/scripts/storage.py" run --prune-under obj/pa41-hosted-editions -- $(PYTHON) "$(ROOT)/scripts/check_pa41_editions.py" --app "$(abspath $(RUSTGM_TEST_APP))"
