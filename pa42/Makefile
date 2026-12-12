include ../scripts/student-assignment.mk

test: test-targets test-hosted
.PHONY: test-targets test-hosted
ifeq ($(origin RUSTGM_TEST_APP),file)
test-targets test-hosted: all
endif
test-targets:
	$(PYTHON) "$(ROOT)/scripts/storage.py" run --prune-under obj/pa42-targets -- $(PYTHON) "$(ROOT)/scripts/check_export_census.py" --target-intrinsics --hosted std --check-target-profile --app "$(abspath $(RUSTGM_TEST_APP))" --out "$(or $(RUSTGM_CHECK_OUT),$(ROOT)/obj/pa42-targets/$$(date +%s%N))"
test-hosted:
	$(PYTHON) "$(ROOT)/scripts/storage.py" run --prune-under obj/pa42-hosted -- $(PYTHON) "$(ROOT)/scripts/check_hosted_fixture.py" --assignment pa42 --run-supported --app "$(abspath $(RUSTGM_TEST_APP))" --out "$(or $(RUSTGM_CHECK_OUT),$(ROOT)/obj/pa42-hosted/$$(date +%s%N))"
