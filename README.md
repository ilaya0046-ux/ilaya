import java.time.LocalDate;

public class Vehicle {
    private String regNo;
    private String ownerName;
    private String model;
    private int mileage;
    private LocalDate lastServiceDate;

    public Vehicle(String regNo, String ownerName, String model, int mileage, LocalDate lastServiceDate) {
        this.regNo = regNo;
        this.ownerName = ownerName;
        this.model = model;
        this.mileage = mileage;
        this.lastServiceDate = lastServiceDate;
    }

    public String getRegNo() { return regNo; }
    public String getOwnerName() { return ownerName; }
    public String getModel() { return model; }
    public int getMileage() { return mileage; }
    public LocalDate getLastServiceDate() { return lastServiceDate; }

    public void setMileage(int mileage) { this.mileage = mileage; }
    public void setLastServiceDate(LocalDate lastServiceDate) { this.lastServiceDate = lastServiceDate; }

    @Override
    public String toString() {
        return model + " (" + regNo + "), Owner: " + ownerName;
    }
}
import java.util.List;

public abstract class ServiceJob {
    public enum Status { OPEN, IN_PROGRESS, READY, DELIVERED }

    protected static int jobCounter = 1000;
    protected int jobId;
    protected Vehicle vehicle;
    protected String serviceType;
    protected List<String> partsUsed;
    protected Status status;

    public ServiceJob(Vehicle vehicle, String serviceType, List<String> partsUsed) {
        this.jobId = jobCounter++;
        this.vehicle = vehicle;
        this.serviceType = serviceType;
        this.partsUsed = partsUsed;
        this.status = Status.OPEN;
    }

    public int getJobId() { return jobId; }
    public Vehicle getVehicle() { return vehicle; }
    public Status getStatus() { return status; }

    public void updateStatus(Status newStatus) {
        if (newStatus.ordinal() >= this.status.ordinal()) {
            this.status = newStatus;
        }
    }

    public abstract double generateInvoice();
    public abstract double generateInvoice(String couponCode); // Overloaded

    @Override
    public String toString() {
        return "#" + jobId + " - " + serviceType + " - " + status + " for " + vehicle;
    }
}

import java.util.List;

public class BasicServiceJob extends ServiceJob {

    public BasicServiceJob(Vehicle vehicle, List<String> partsUsed) {
        super(vehicle, "Basic", partsUsed);
    }

    


@Override
    public double generateInvoice() {
        double partsCost = partsUsed.size() * 200;
        double labor = 500;
        return partsCost + labor;
    }

    @Override
    public double generateInvoice(String couponCode) {
        double total = generateInvoice();
        if ("BASIC10".equalsIgnoreCase(couponCode)) {
            return total * 0.9;
        }
        return total;
    }
}

import java.util.List;

public class PremiumServiceJob extends ServiceJob {

    public PremiumServiceJob(Vehicle vehicle, List<String> partsUsed) {
        super(vehicle, "Premium", partsUsed);
    }

    @Override
    public double generateInvoice() {
        double partsCost = partsUsed.size() * 300;
        double labor = 1000;
        return partsCost + labor;
    }

    @Override
    public double generateInvoice(String couponCode) {
        double total = generateInvoice();
        if ("PREMIUM20".equalsIgnoreCase(couponCode)) {
            return total * 0.8;
        }
        return total;
    }
}

import java.util.ArrayList;
import java.util.List;

public class Mechanic {
    private int mechId;
    private String name;
    private String grade;
    private List<String> skills;
    private List<ServiceJob> assignedJobs;

    public Mechanic(int mechId, String name, String grade, List<String> skills) {
        this.mechId = mechId;
        this.name = name;
        this.grade = grade;
       

 this.skills = skills;
        this.assignedJobs = new ArrayList<>();
    }

    public void assignJob(ServiceJob job) {
        assignedJobs.add(job);
    }

    public int getTotalJobs() {
        return assignedJobs.size();
    }

    public String getName() {
        return name;
    }

    public List<ServiceJob> getAssignedJobs() {
        return assignedJobs;
    }

    @Override
    public String toString() {
        return "Mechanic " + name + " (" + mechId + "), Grade: " + grade;
    }
}

import java.util.*;

public class WorkshopService {
    private Map<Integer, ServiceJob> jobMap = new HashMap<>();
    private Map<Integer, Mechanic> mechanicMap = new HashMap<>();

    public void createMechanic(Mechanic mech) {
        mechanicMap.put(mech.mechId, mech);
    }

    public ServiceJob createJob(String type, Vehicle vehicle, List<String> partsUsed) {
        ServiceJob job;
        if ("Basic".equalsIgnoreCase(type)) {
            job = new BasicServiceJob(vehicle, partsUsed);
        } else {
            job = new PremiumServiceJob(vehicle, partsUsed);
        }
        jobMap.put(job.getJobId(), job);
        return job;
    }

    public boolean assignMechanic(int jobId, int mechId) {
        ServiceJob job = jobMap.get(jobId);
        Mechanic mech = mechanicMap.get(mechId);
        if (job != null && mech != null) {
            mech.assignJob(job);
            return true;
        }
        return false;
    }

    public boolean updateStatus(int jobId, ServiceJob.Status newStatus) {
       

 ServiceJob job = jobMap.get(jobId);
        if (job != null) {
            job.updateStatus(newStatus);
            return true;
        }
        return false;
    }

    public double billCustomer(int jobId, String couponCode) {
        ServiceJob job = jobMap.get(jobId);
        if (job != null) {
            return job.generateInvoice(couponCode);
        }
        return 0;
    }

    public void printMechanicProductivity() {
        for (Mechanic mech : mechanicMap.values()) {
            System.out.println(mech + " - Jobs Completed: " + mech.getTotalJobs());
        }
    }

    public void listJobs() {
        for (ServiceJob job : jobMap.values()) {
            System.out.println(job);
        }
    }
}

import java.time.LocalDate;
import java.util.Arrays;
import java.util.List;

public class WorkshopAppMain {
    public static void main(String[] args) {
        WorkshopService service = new WorkshopService();

        // Register Vehicles
        Vehicle v1 = new Vehicle("KA01AB1234", "John Doe", "Honda City", 45000, LocalDate.of(2023, 5, 10));
        Vehicle v2 = new Vehicle("KA02CD5678", "Alice Smith", "Toyota Innova", 65000, LocalDate.of(2023, 6, 20));

        // Create Mechanics
        Mechanic m1 = new Mechanic(1, "Ravi", "A", Arrays.asList("Engine", "Brakes"));
        Mechanic m2 = new Mechanic(2, "Arun", "B", Arrays.asList("AC", "Electrical"));

        service.createMechanic(m1);
        service.createMechanic(m2);

        // Create Jobs
        ServiceJob job1 = service.createJob("Basic", v1, Arrays.asList("Oil", "Filter"));
        ServiceJob job2 = service.createJob("Premium", v2, Arrays.asList("Clutch", "Coolant", "Brake Pads"));

        // Assign Mechanics
        service.assignMechanic(job1.getJobId(), 1);
        service.assignMechanic(job2.getJobId(), 2);

       
 // Update Statuses
        service.updateStatus(job1.getJobId(), ServiceJob.Status.IN_PROGRESS);
        service.updateStatus(job1.getJobId(), ServiceJob.Status.READY);
        service.updateStatus(job1.getJobId(), ServiceJob.Status.DELIVERED);

        // Billing
        double bill1 = service.billCustomer(job1.getJob


<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/456e9c5d-112b-4e61-b06b-aab36aa13b3f" />
