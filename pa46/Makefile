include ../scripts/student-assignment.mk
include ../scripts/self_host.mk

test: test-hosted
.PHONY: test-hosted
ifeq ($(origin RUSTGM_TEST_APP),file)
test-hosted: all
endif
test-hosted:
	$(PYTHON) "$(ROOT)/scripts/storage.py" run --prune-under obj/pa46-hosted -- $(PYTHON) "$(ROOT)/scripts/check_hosted_fixture.py" --assignment pa46 --app "$(abspath $(RUSTGM_TEST_APP))" --out "$(or $(RUSTGM_CHECK_OUT),$(ROOT)/obj/pa46-hosted/$$(date +%s%N))"
